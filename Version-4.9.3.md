## Application proposal
**The aim of application** - to provide integration with HashiCorp Vault. Vault can be used for keeping different sensitive data, including configuration settings. Plugin is intended for generating for each View area each CloudStack account two individual tokens (one of them ro, another rw) Vault and for creating related ACL, which set the View area:

|*Scope*|ACL|*Tokens*|*ACS Tokens Placement & name*|*Event*|
|---------|---------|---------|---------|---------|
|secret/cs/accounts/<accountuuid>|acl_<accountuuid>_ro, acl_<accountuuid>_rw|RO/RW|usertags.vault_ro,usertags.vault_rw|on user creation for account|
|secret/cs/vms/<vmuuid>|acl_<accountuuid>_<vmuuid>_ro, acl_<accountuuid>_<vmuuid>_rw|RO/RW|vmtags.vault_ro, vmtags.vault_rw|on vm creation|

The concept of the plugin: when VM starts it is possible to pass it exact information which can be used for useful acting. Idea is to pass to VM following information:  
1. Vault Server URL
2. Account namespace
3. Account token RW - optional
4. Account token RO - optional
5. VM namespace
6. VM token RW - optional
7.  VM token RO - optional
8. ... other information

It will allow VM get from Vault needed data for auto configuration and back Vault some useful information.   

Accordingly, different tokens define various VM’s abilities. For example, If  Account Token RW was sent, it allows VM to set needed variables within a whole account. Others tokens act in the same way in their View area which is set using ACL. 

The system must support tokens’ renewal because all tokens have life time which is set in Vault. Renewal isn't needed if the lifetime is long (for example 5 years). 

Tokens for an account are stored in Apache Cloudstack (ACS) user tags, it is due to ACS doesn’t support tags for an account. Thus, since a lot of users can exist in one account, all of them should have the same tokens. When a new user is created, the application should track that there are existing tags and just to copy them, not to create a new one. 

Tokens for VM are stored in VM's tags. They are created when  VM creating event appears.

In case that application during the periodical check, detects account’s user who doesn't have tokens Vault and ACL, the application should create them according to the next rules:

1. If some user has no token(s) but it(they) exist(s) for others users within current account then token(s) is(are) copied from these users.
2. If no one account has token(s) then it(they) is(are) created for all users within this account (the same couple). 
3. If VM has no token(s) then it(they) is(are)created and recorded in VM. 


*Events generation about the object*
All events arise in ACS and exported to Apache Kafka in form of JSON.
Example of user creating event is listed below: 

```{
 "Role":"e767a39b-6b93-11e7-81e3-06565200012c",
 "Account":"54d5f55c-5311-48db-bbb8-c44c5175cb2a",
 "eventDateTime":"2017-07-23 14:09:08 +0700",
 "entityuuid":"4de64270-7bd7-4932-811a-c7ca7916cd2d",
 "description":"Successfully completed creating User. Account Name: null, DomainId:1",
 "event":"USER.CREATE",
 "Domain":"8a90b067-6b93-11e7-81e3-06565200012c",
 "user":"f484a624-6b93-11e7-81e3-06565200012c",
 "account":"f4849ae2-6b93-11e7-81e3-06565200012c",
 "entity":"com.cloud.user.User","status":"Completed" 
}
```

Field ‘entityuuid’ defines user name who is creating within the account. In this case, application when reading event from Kafka should do further actions: 
asks all users who are belonged for this account and asks user tags. Then tries to find  "vault_ro" and "vault_rw" tags. If tags were found, they should be recorded to created user (also tags should be recorded to others user for whom these tags don’t exist). If no one account’s user doesn’t have these tags, then token and ACL are created according to the address which is described above in the table. And these tokens are recorded to all user accounts in tags under the vault_ro and vault_rw names.
 

If reading occurs from Kafka queue and VM creating event is detected then ACL and tokens are created for this VM.

During system configuration, the token time life (in days) and period of renewal are set. 

When the application receives events as deleting of VM, account, and a user then AC, tokens, and data are deleted. 

The application should support Leader-Follower registration using Zookeeper + Curator (Leader Election Latch).




Data which is stored in tags 

User Tags

|*Tag*|*Description*|
|---------|---------|
|vault.token.r|read only token for account|
|vault.token.w|write only token for account|
|vault.path|path where account data are located|

VM Tags

|*Tag*|*Description*|
|---------|---------|
|vault.token.r|read only token for account|
|vault.token.w|write only token for account|
|vault.path|path where VM data are located|


Configuration parameters of application 
 com.typesafe.config. is used.  Need to support run using Docker. 


1. kafka servers list
2. kafka topic (def: cs)
3. vault url
4. vault root token
5. CS API URL list (random, on failure switch to next)
6. CS API key
7. CS secret key
8. CS retry delay (def: 1000:10000 msec)
9. CS retry count (6, -1 means forever)
10. vault retry delay (def 1000:10000 msec)
11. vault retry count (6, -1 means forever)
12. token parameters (all vault care about)
13. accounts vault basic path (default: secret/cs/accounts/<uuid>)
14. vms vault basic path (default: secret/cs/vms/<uuid>)

## Requirements