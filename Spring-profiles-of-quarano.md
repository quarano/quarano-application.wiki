Quarano uses spring profiles to configure some behaviour regarding database and testdata handling and other things.

This overview shows which interface triggers which behaviour:

|                 | drop all tables on startup | use flyway migration sets to   create DB structur | is h2 inmemory database | create testdata | enable JMX | comments                                                       |
|-----------------|:--------------------------:|:-------------------------------------------------:|:-----------------------:|:---------------:|:----------:|----------------------------------------------------------------|
| prod            |             no             |                        yes                        |            no           |        no       |     no     |                                                                |
| !prod           |             no             |                        yes                        |            no           |       yes       |     no     |                                                                |
| develop         |             yes            |                        yes                        |            no           |        no       |     no     |                                                                |
| integrationtest |             no             |                        yes                        |           yes           |        no       |     no     |                                                                |
| cloud           |             no             |                        yes                        |            no           |        no       |     yes    | default profile of cloud foundry                               |
| local           |             no             |                        yes                        |            no           |        no       |     no     | .git ignore, for local settings like loke postge-DB or logging |

You can combine profiles to achieve a specific set of features. For example if you have a local properties file which configures a local postgres db, you can activate the following profile to get the described behaviour:

-Dspring.profiles.active= = prod, local   

which leads to the following behaviour:
* application will use your `application-local.properties` to choose the DB instance
* tables will NOT be dropped on startup
* flyway will update the DB structure based on the migration sets of the application
* no test data will be generated

Important: Settings of profiles that come later in the list succeed over the profiles at the beginning of the list  (in our example local settings overwrite prod settings if configured in porth property files)

	
