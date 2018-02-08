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
Also tokens duplicated in ZooKeeper, for the entity deletion handling.

Tokens for VM are stored in VM's tags. They are created when  VM creating event appears.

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
1. get an user account
2. get the account users
3. get a tag list of each user and select only vault tags
4. if the list of tokens is empty or does not contain the mandatory vault tokens ('RO' token and 'RW' token): \
        try to retrieve account tokens from zookeeper \
        if the tokens don't exist: \
        4.1. the tokens are created in vault \
        4.2. zookeeper nodes are created for keeping account tokens \
        4.3. write the vault tokens to zookeeper (in case of an exception, the tokens will be revoked) \
5. create 'vaultPrefix' and/or 'vaultUrl' tags if they do not exist
6. write the tags in CloudStack as user tags for all users within the user account if vault tags was empty, or write the tags only into the user tags otherwise 
 

If reading occurs from Kafka queue and VM creating event is detected then ACL and tokens are created for this VM.

During system configuration, the token time life (in days) and period of renewal are set. 

When the application receives events as deleting of VM and account then AC, tokens, and data are deleted. 

The application should support Leader-Follower registration using Zookeeper + Curator (Leader Election Latch).




Data which is stored in tags 

User Tags

|*Tag*|*Description*|
|---------|---------|
|vault.token.r|read only token for account|
|vault.token.w|write only token for account|
|vault.prefix|path where Account data are located|
|vault.host|endpoint of Vault server|

VM Tags

|*Tag*|*Description*|
|---------|---------|
|vault.token.r|read only token for account|
|vault.token.w|write only token for account|
|vault.prefix|path where VM data are located|
|vault.host|endpoint of Vault server|


Configuration parameters of application 
 com.typesafe.config. is used.  Need to support run using Docker. 


1. kafka servers list
2. kafka topic (def: cs)
3. vault url
4. vault root token
5. ZooKeeper url
6. ZooKeeper retry delay (def: 1000 msec)
7. CS API URL list (random, on failure switch to next)
8. CS API key
9. CS secret key
10. CS retry delay (def: 1000 msec)
11. vault retry delay (def: 1000 msec)
12. token parameters (all vault care about)
13. accounts vault basic path (default: secret/cs/accounts/<uuid>)
14. vms vault basic path (default: secret/cs/vms/<uuid>)


