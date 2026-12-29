# Automating users and OUs in Active Directory with PowerShell

Second Active Directory lab. I reuse the `tailwindtraders.internal` domain and the machines from my previous lab, and focus on automating the creation of organizational units (OUs) and users from a CSV file with PowerShell. At the end, I also configured the DHCP service on the same server.

The users and departments are fictional, and I do not publish any passwords.

## Environment

| | |
|---|---|
| Domain | `tailwindtraders.internal`, from the previous lab |
| Server | TAILWIND-DC1, Windows Server 2022, domain controller |
| Tools | Windows PowerShell with the ActiveDirectory module, and VS Code to write the script |

## Phase 1: Project structure

I created a folder for the project with `scripts/` for the script, `data/` for the CSV, and `images/` for the screenshots.

```text
ad-powershell-automation/
├── data/
│   └── users-sample.csv
├── scripts/
│   └── Import-ADUsers.ps1
└── images/
```

*Why:* separating the data from the code makes it possible to use the same script with another CSV without modifying it.

![Project structure created from the VS Code terminal](01-project-structure.png)

## Phase 2: The CSV and the script

I prepared a CSV with 5 fictional users distributed across 5 departments (`Sales`, `IT`, `Finance`, `HR`, and `Operations`). These are its columns:

```text
SamAccountName,GivenName,Surname,OUPath,Department,Title
```

The `Import-ADUsers.ps1` script takes three mandatory parameters: `-CsvPath`, `-DomainUpnSuffix`, and `-InitialPassword`. It does two things:

1. Creates the OUs listed in the CSV if they do not already exist.
2. Iterates through the rows and checks whether each user already exists. If so, it issues a warning and moves on to the next user. If not, it creates the account with the UPN `user@suffix`.

This is the check:

```powershell
foreach ($row in $rows) {
    $sam = $row.SamAccountName.Trim()
    if (Get-ADUser -Filter "SamAccountName -eq '$sam'" -ErrorAction SilentlyContinue) {
        Write-Warning "User $sam already exists; skipping."
        continue
    }
    # ...user creation
}
```

*Why:* the password is a `SecureString`, so it does not appear in plain text or in the script. Checking before creating also makes the script *idempotent*: if I run it twice, it does not duplicate anything or break.

![The CSV and the script open in VS Code](02-csv-and-script-setup.png)

## Phase 3: Running the script and testing idempotency

I transferred the CSV and the script to TAILWIND-DC1 and ran the script. I enabled script execution for that session only (`-Scope Process`), and prompted for the password using `Read-Host -AsSecureString`:

```powershell
cd C:\lab\ad-powershell-automation
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

$pwd = Read-Host "Initial password for test users" -AsSecureString
.\scripts\Import-ADUsers.ps1 -CsvPath .\data\users-sample.csv -DomainUpnSuffix "tailwindtraders.internal" -InitialPassword $pwd
```

The first run created the OUs and the users. When I ran it a second time, the script issued a `WARNING` for each user and continued without creating duplicates. I then checked the OUs:

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "DC=tailwindtraders,DC=internal" | Select-Object Name, DistinguishedName
```

The five new OUs (`Sales`, `IT`, `Finance`, `HR`, and `Operations`) appear alongside those I already had from the previous lab.

*Why:* changing the execution policy for the session only avoids leaving the server with a more permissive configuration than necessary.

![Second script run with warnings, and the newly created OUs](03-idempotency-and-ous.png)

## Phase 4: The accounts were disabled

When checking with `Get-ADUser`, the five users existed, but with `Enabled = False`:

```powershell
Get-ADUser -Filter * -SearchBase "DC=tailwindtraders,DC=internal" | Select-Object SamAccountName, Enabled
```

![The five new users with Enabled set to False](04-users-created-disabled.png)

I tried to enable them directly with `Enable-ADAccount`, but it failed with `ADPasswordComplexityException`: *"The password does not meet the length, complexity, or history requirement of the domain"*.

![ADPasswordComplexityException error when enabling the accounts](05-troubleshooting-password-policy.png)

*Why it happened:* an account cannot be enabled if its password does not meet the domain policy. The current policy is the one I configured in the previous lab (a minimum of 14 characters and complexity requirements), and the initial password I used for testing did not meet it. The script created the accounts, but they remained disabled.

## Phase 5: Fixing the password and enabling the accounts

The solution was to first assign a password that met the policy using `Set-ADAccountPassword -Reset`, and then enable each account:

```powershell
$pwd = Read-Host "New secure password" -AsSecureString

'j.rossi','m.bianchi','l.ferrari','s.russo','a.conti' | ForEach-Object {
    Set-ADAccountPassword -Identity $_ -Reset -NewPassword $pwd
    Enable-ADAccount -Identity $_
}

Get-ADUser -Filter * -SearchBase "DC=tailwindtraders,DC=internal" | Select-Object SamAccountName, Enabled
```

All five accounts now had `Enabled = True`. The list also includes the users from the previous lab: `MelbourneContractor` is still intentionally disabled because I disabled it in that lab.

I used the same password for all five because this is a lab. In a real environment, each user would have a different temporary password and would be required to change it at first logon.

![The five new accounts with Enabled set to True](06-users-enabled-validation.png)

## Phase 6: A CSV with 150 users

To see how the script behaves with a larger volume of data, I used PowerShell to generate a fictional CSV with 150 users (`user001` to `user150`), evenly distributed across the 5 departments: 30 accounts in each of `Finance`, `HR`, `IT`, `Operations`, and `Sales`. It uses the same columns and the same `OUPath` paths pointing to `tailwindtraders.internal`.

The generator iterates from 1 to 150 and, on each iteration, selects a department, a first name, and a surname from short lists, and builds the user account name using its number:

```powershell
$users = for ($i = 1; $i -le 150; $i++) {
    $dept  = $departments[($i - 1) % $departments.Count]
    $given = $firstNames[($i - 1) % $firstNames.Count]
    $sur   = $lastNames[(($i * 3) - 1) % $lastNames.Count]
    $num   = '{0:D3}' -f $i
    $sam   = "user$num"
    # ...build the user with its columns
}

$users | Export-Csv -Path .\data\users-150.csv -NoTypeInformation -Encoding UTF8
```

Before making any changes to Active Directory, I checked the file:

```powershell
$rows = Import-Csv .\data\users-150.csv
"Total rows: $($rows.Count)"
$rows | Select-Object -First 5 | Format-Table -AutoSize
$rows | Group-Object Department | Select-Object Name, Count | Sort-Object Name | Format-Table -AutoSize
```

The output shows 150 rows, 30 per department.

*Why:* validating the volume, distribution, and first few rows before importing prevents corrupted or unevenly distributed data from being introduced into the domain.

![Script that generates the CSV with 150 users](07a-users-150-csv-script.png)

![CSV validation: 150 rows and 30 users per department](07b-users-150-csv-validation.png)

## Phase 7: Error 8305, CN collision

When running `Import-ADUsers.ps1` with `users-150.csv` for the first time, `New-ADUser` failed on several rows with `ActiveDirectoryServer:8305`: *"An attempt was made to add an object to the directory with a name that is already in use"*.

![New-ADUser error 8305 caused by a CN collision when importing the 150 users](08-error-8305-cn-collision.png)

*Why it happened:* the idempotency check looks at the `SamAccountName` (`user001` to `user150`), which was indeed unique. However, my generator uses short lists of first names and surnames, so combinations such as `Marco Ferrari` or `Giulia Romano` are repeated within the same OU. In Active Directory, the `CN` (the name of the object within its OU) must be unique within that OU, and the script built it using only the first name and surname. The `SamAccountName` is the logon name, while the `CN` is the name of the object in the directory: these are two separate checks.

This time, the error was not related to the password: I was already using one that met the policy (14 or more characters and complexity requirements), as I learned in phase 4.

## Phase 8: The solution, execution times, and validation

I deleted the `user*` users left behind by the failed run and modified the script so that the `CN` (`-Name`) includes the `SamAccountName`: `FirstName LastName (userXXX)`. I kept the `DisplayName` clean: `FirstName LastName`.

I then measured the execution time using `[System.Diagnostics.Stopwatch]`:

```powershell
$sw = [System.Diagnostics.Stopwatch]::StartNew()
.\scripts\Import-ADUsers.ps1 -CsvPath .\data\users-150.csv -DomainUpnSuffix "tailwindtraders.internal" -InitialPassword $pwd
$sw.Stop()

"Total time: {0:N2} s ({1:N2} min)" -f $sw.Elapsed.TotalSeconds, $sw.Elapsed.TotalMinutes
```

I measured the second run, which tested idempotency, in the same way.

| Operation | Volume | Result | Time |
|---|---:|---|---:|
| Initial creation (`Import-ADUsers.ps1`) | 150 users | 150 created (`Enabled = True`) | 12.03 s (0.20 min) |
| Second run (idempotency) | 150 users | 150 skipped with `WARNING` (0 duplicates) | 1.49 s (0.02 min) |

*Why:* measuring the execution time gives me a reference point: creating 150 users takes about 12 seconds, and the second run only checks and skips them, which is why it takes much less time.

To verify the result, I counted the users by department and by status:

```powershell
Get-ADUser -Filter "SamAccountName -like 'user*'" -SearchBase "DC=tailwindtraders,DC=internal" -Properties Department |
    Group-Object Department | Select-Object Name, Count | Sort-Object Name | Format-Table -AutoSize

Get-ADUser -Filter "SamAccountName -like 'user*'" -SearchBase "DC=tailwindtraders,DC=internal" |
    Group-Object Enabled | Select-Object Name, Count | Format-Table -AutoSize
```

The output shows 30 users in each department and all 150 with `Enabled = True`.

![End of the 150-user import and total execution time of 12.03 s](09-users-150-import-runtime.png)

![User count by department, enabled accounts, and start of the second run](10a-users-150-validation-and-idempotency.png)

![End of the second run with skip warnings and 1.49 s](10b-users-150-validation-and-idempotency.png)

## Phase 9: Verifying the results in the graphical console

Finally, I opened `dsa.msc` and checked the `Sales` OU: users with the same first name and surname coexist without conflicts thanks to the `(userXXX)` suffix in the `CN`.

![Users in the Sales OU in Active Directory Users and Computers, with unique CNs](11-users-150-dsa-msc.png)

## Phase 10: Installing and authorizing the DHCP role on DC1

To complete the domain infrastructure, I installed the DHCP Server role on `TAILWIND-DC1` (`10.10.10.10`) with PowerShell and authorized it in Active Directory:

```powershell
Install-WindowsFeature -Name DHCP -IncludeManagementTools

Add-DhcpServerInDC -DnsName "TAILWIND-DC1.tailwindtraders.internal" -IPAddress 10.10.10.10
```

I then verified both:

```powershell
Get-WindowsFeature -Name DHCP
Get-DhcpServerInDC
```

The first command shows the role as `Installed`, and the second lists DC1 as an authorized DHCP server in the domain.

*Why:* in a domain, a DHCP server does not assign addresses until it is authorized in Active Directory. This protects against DHCP servers that someone might connect without permission. I did it with PowerShell, as with the rest of the lab, so I could repeat it.

![DHCP role installed and server authorized in the domain](12-dhcp-install-and-authorize.png)

## Phase 11: Creating the scope and its options

I created an active scope called `Lab-Office-LAN` for the `10.10.10.0/24` subnet, with the range `10.10.10.100` to `10.10.10.200`, and configured its basic options: default gateway, DNS server, and domain name.

```powershell
Add-DhcpServerv4Scope -Name "Lab-Office-LAN" `
    -StartRange 10.10.10.100 `
    -EndRange 10.10.10.200 `
    -SubnetMask 255.255.255.0 `
    -State Active

Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 `
    -Router 10.10.10.1 `
    -DnsDomain "tailwindtraders.internal" `
    -DnsServer 10.10.10.10
```

I then verified it:

```powershell
Get-DhcpServerv4Scope | Format-Table ScopeId, Name, State, StartRange, EndRange -AutoSize
Get-DhcpServerv4OptionValue -ScopeId 10.10.10.0 | Format-Table OptionId, Name, Value -AutoSize
```

The output shows the active `Lab-Office-LAN` scope with its range, and the options with `Router` = `10.10.10.1`, `DNS Servers` = `10.10.10.10`, and `DNS Domain Name` = `tailwindtraders.internal`. The `Lease` option (the lease duration) is also shown as `691200` seconds, which is 8 days. I did not change it.

*Why:* with the router, DNS, and domain configured in the scope, any machine that receives an IP address can reach external networks and resolve internal `tailwindtraders.internal` names without manual configuration. The range starts at `.100` to avoid overlapping with the servers' static IP addresses (`.10` and `.20`). And since the VirtualBox NAT Network has no DHCP service of its own (I disabled it in the first lab), there are no two servers assigning IP addresses.

![Active Lab-Office-LAN scope and its options, verified with PowerShell](13-dhcp-scope-and-options.png)

## Phase 12: Verifying the results in the graphical console

Just as I did with `dsa.msc` for Active Directory, I opened `dhcpmgmt.msc` to view it in the console. `tailwind-dc1.tailwindtraders.internal` appears with `IPv4` active, and within it, the `Scope [10.10.10.0] Lab-Office-LAN` scope with its options:

- `003 Router`: `10.10.10.1`
- `006 DNS Servers`: `10.10.10.10`
- `015 DNS Domain Name`: `tailwindtraders.internal`

![DHCP console with the Lab-Office-LAN scope and its options](14-dhcp-server-gui-scope.png)

**What I could not test.** I still need to verify that a machine actually receives an IP address from the scope (the *lease*). I was planning to test it with `MBR1`, but it has a static IP address, so it is not the right client. And with 8 GB of RAM, it is difficult for me to run another machine alongside DC1. When I test it, I will use a lightweight VM on the same network and check the lease with `Get-DhcpServerv4Lease`.

## What I learned

- The domain password policy also affects what I automate: what I configured in the previous lab appeared here as an error.
- A script that can be run several times without breaking anything is much easier to test.
- After creating something, it needs to be verified: the users existed, but they could not be used.
- The error message said exactly what was wrong. This time, I read it in full from the beginning.
- Having a unique `SamAccountName` is not enough: the `CN` must also be unique within its OU.
- Testing with 150 users instead of 5 revealed an issue that did not appear with a small amount of data.
- In a domain, a DHCP server must be authorized in Active Directory before assigning IP addresses.
- The DHCP range must exclude the servers' static IP addresses to avoid overlaps.
