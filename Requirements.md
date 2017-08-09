*Requirements* Milestone1

|ID|Title|Description|Ticket|Status|
|---------|---------|---------|---------|---------|
|1|Detection of events|Application should detect creating and deleting events for account/user and VM. See ‘Data which is stored in tags’.|#|TD|
|2|ACL|Application should support ACL - give needed rights to account or VM|#|TD|
|3|ro and rw tokens|Application should support two types of tokens: rw and ro|#|TD|
|4|Token’s lifetime|Token should have lifetime which is setted in Application configuration|#|TD|
|5|Token’s storing|Tokens for account are stored in ACS user tags|#|TD|
|6|Offset storing|Offset should be stored in Apache Zookeeper|#|TD|
|7|Leader-Follower registration|Application should support Leader-Follower registration using Zookeeper + Curator (Leader Election Latch).|#|TD|
|8|Work with Kafka|The main application thread has got one consumer subscribed to a topic. The consumer is responsible for retrieving records and saving offsets, and it is necessary to filter the records before processing because not all records (that are CS events) should be processed. Each suitable record should be processed in the separate Future. While all records will not be processed the main thread is waiting.|#|TBD|
|9|Unit tests|Application should be covered with unit tests using mocks for external components|#|TD|
|10|Integration tests|Application should be covered with integration tests using real external components|#|TD|
|11|Logging|Application should write logs on each action|#|TD|
|12|Libraries usage|The list of libraries: br.com.autonomiccs.apache-cloudstack-java-client, com.bettercloud.vault-java-driver, com.typesafe.config, com.typesafe.scala-logging, org.slf4j.slf4j-api, org.apache.kafka.kafka_2.12, com.fasterxml.jackson.core.jackson-databind, com.fasterxml.jackson.module.jackson-module-scala_2.12 |#|TBD|
|13|Application config|Application config should provide the further settings: kafka servers list, kafka topic (def: cs), vault url, vault root token, CS API URL list (random, on failure switch to next), CS API key, CS secret key, CS retry, delay (def: 1000:10000 msec), CS retry count (6, -1 means forever), vault retry delay (def 1000:10000 msec), vault retry count (6, -1 means forever), token parameters (all vault care about), accounts vault basic path (default: secret/cs/accounts/<uuid>), vms vault basic path (default: secret/cs/vms/<uuid>)|#|TBD|
|14|Creating rules|1. If some user has no token(s) but it(they) exist(s) for others users within current account then token(s) is(are) copied from these users. 2. If no one account has token(s) then it(they) is(are) created for all users within this account (the same couple). 3. If VM has no token(s) then it(they) is(are)created and recorded in VM.|#|TBD|
|15|Processing events after failure|Application should has retry count and retry time for connacting to Cloudstack, Vault and Kafka? After reaching the limit of retry time and count, application should give error and kill the Docker container.|#|TBD|
|16|Application build|Application should be built using Docker|#|TD|


*Requirements* Milestone2

|ID|Title|Description|Ticket|Status|
|---------|---------|---------|---------|---------|
|16|Periodical updates check|...|#|TBD|
|17|Deleting rules|When application receives events as deleting of VM, account and user  then AC, tokens and data are deleted. 1) When user is deleted - delete the same tags for all users? 2) When VM is deleted - delete tags for this VM and for users? 3) When account deleted - for all users and account?|#|TBD|