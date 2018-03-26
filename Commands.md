## Everyone
### Info
#### Parameters:
* user: Name/mention of user.
#### Description:
Shows info about selected user.
#### Usage:
```
/info @Creeperman007#1171
```
#### Expected response:
```
Warnings: 0
Kicks: 0
```
***
### Example
#### Parameters:
* command: Command to show example of (without prefix).
#### Description:
Shows example usage of specified command
#### Usage:
```
/example warn
```
#### Expected response:
```
/warn @Creeperman007#1171 Spamming
```
***
## Admins
> Added using [/addusr]() command
### Ban
#### Parameters:
* user: Name/mention of user.
* <rest>reason: Reason for ban.
#### Description:
Bans selected user. User's kick count must be multiple of 5 in order to be kicked.
#### Usage:
```
/ban @Creeperman#1171 A really good reason
```
#### Expected response:
```
Banned @Creeperman#1171 for A really good reason
```
***
### Kick
#### Parameters:
* user: Name/mention of user.
* <rest>reason: Reason for kick.
#### Description:
Kicks selected user. User's current warning count needs to be 3
#### Usage:
```
/kick @Creeperman#1171 A really good reason
```
#### Expected response:
```
Kicked @Creeperman#1171 for A really good reason
```
***
### Warn
#### Parameters:
* user: Name/mention of user.
* <rest>reason: Reason for warning.
#### Description:
Warns selected user.
#### Usage:
```
/warn @Creeperman#1171 A really good reason
```
#### Expected response:
```
Warned: @Creeperman007#1171
Reason: A really good reason
Warning 1/3
```