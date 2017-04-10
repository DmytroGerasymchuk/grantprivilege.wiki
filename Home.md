# How exactly it works?

Just call it from the command line! The syntax ist:

grantprivilege.exe **ACCOUNT-NAME** **RIGHT-OR-PRIVILEGE-NAME-OR-SHORTCUT**

**ACCOUNT-NAME** --> name of target Windows account, for example DOMAIN\USER<br/>
**RIGHT-OR-PRIVILEGE-NAME-OR-SHORTCUT** --> string constant which defines which right or privilege to grant, see the following lists:

**Shortcuts**<br/>
sql --> SeLockMemoryPrivilege plus SeManageVolumePrivilege

**Account Rights Constants**<br/>
SeBatchLogonRight<br/>
SeDenyBatchLogonRight<br/>
SeDenyInteractiveLogonRight<br/>
SeDenyNetworkLogonRight<br/>
SeDenyRemoteInteractiveLogonRight<br/>
SeDenyServiceLogonRight<br/>
SeInteractiveLogonRight<br/>
SeNetworkLogonRight<br/>
SeRemoteInteractiveLogonRight<br/>
SeServiceLogonRight<br/>

**Privilege Constants**<br/>
SeAssignPrimaryTokenPrivilege --> Replace a process-level token<br/>
SeAuditPrivilege --> Generate security audits<br/>
SeBackupPrivilege --> Back up files and directories<br/>
SeChangeNotifyPrivilege --> Bypass traverse checking<br/>
SeCreateGlobalPrivilege --> Create global objects<br/>
SeCreatePagefilePrivilege --> Create a pagefile<br/>
SeCreatePermanentPrivilege --> Create permanent shared objects<br/>
SeCreateSymbolicLinkPrivilege --> Create symbolic links<br/>
SeCreateTokenPrivilege --> Create a token object<br/>
SeDebugPrivilege --> Debug programs<br/>
SeEnableDelegationPrivilege --> Enable computer and user accounts to be trusted for delegation<br/>
SeImpersonatePrivilege --> Impersonate a client after authentication<br/>
SeIncreaseBasePriorityPrivilege --> Increase scheduling priority<br/>
SeIncreaseQuotaPrivilege --> Adjust memory quotas for a process<br/>
SeIncreaseWorkingSetPrivilege --> Increase a process working set<br/>
SeLoadDriverPrivilege --> Load and unload device drivers<br/>
SeLockMemoryPrivilege --> Lock pages in memory<br/>
SeMachineAccountPrivilege --> Add workstations to domain<br/>
SeManageVolumePrivilege --> Manage the files on a volume<br/>
SeProfileSingleProcessPrivilege --> Profile single process<br/>
SeRelabelPrivilege --> Modify an object label<br/>
SeRemoteShutdownPrivilege --> Force shutdown from a remote system<br/>
SeRestorePrivilege --> Restore files and directories<br/>
SeSecurityPrivilege --> Manage auditing and security log<br/>
SeShutdownPrivilege --> Shut down the system<br/>
SeSyncAgentPrivilege --> Synchronize directory service data<br/>
SeSystemEnvironmentPrivilege --> Modify firmware environment values<br/>
SeSystemProfilePrivilege --> Profile system performance<br/>
SeSystemtimePrivilege --> Change the system time<br/>
SeTakeOwnershipPrivilege --> Take ownership of files or other objects<br/>
SeTcbPrivilege --> Act as part of the operating system<br/>
SeTimeZonePrivilege --> Change the time zone<br/>
SeTrustedCredManAccessPrivilege --> Access Credential Manager as a trusted caller<br/>
SeUndockPrivilege --> Remove computer from docking station<br/>
SeUnsolicitedInputPrivilege --> Required to read unsolicited input from a terminal device<br/>