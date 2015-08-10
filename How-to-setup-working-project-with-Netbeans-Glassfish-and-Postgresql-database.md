# SQL based database for game data
## Postgresql JDBC driver installation
1. Download Postgresql [JDBC41 Postgresql Driver](https://jdbc.postgresql.org/download.html)
2. Copy downloaded file into ${GLASFISH_HOME}/domains/${domain used for deployment of application}/lib
3. Restart Glassfish to load jar with driver

## Create JDBC Connection Pool
This steps are expecting there is Postgresql database running on loop back address and using default port for listening to connection. Postgresql also must contains database owned by user discworld with name DiscWorldDB. Postgresql must allow log in for users with different user name than system (no ident authentication for loop back address)
### By using Web Admin UI 
1. Glassfish executed by Netbeans response on this [ local address](http://localhost:4848/)
2. In menu Resources/JDBC select sub menu JDBC Connection Pools 
3. Press button New under Pools title
4. Fill first page of wizard by following data:
       1. Pool Name: Postgresql Pool
       2. Resource Type: javax.sql.DataSource
       3. Database Driver Vendor: Postgresql 
5. Press Next button to move into second page of wizard
6. Clean up all Additional Properties in bottom of page
7. Create new additional properties with following names and values:
       1. URL: jdbc:postgresql://127.0.0.1:5432/DiscWorldDB
       2. password: 123456
       3. user: discworld
8. Press Finish button to create new connection pool.
 
## Create JDBC Resources
1. In menu Resources/JDBC select sub menu JDBC Resources 
2. Press button New under Resources title
3. Fill page input field by following data:
       1. JNDI Name: jdbc/discworld
       2. Pool Name: Postgresql Pool
4. Press OK button to create new resource

# LDAP database for user management
This steps are expecting installed LDAP database which is listening on loop back interface on standard port and allow access for search without authentication.
## Create LDAP realm in Glassfish server
### By using Web Admin UI 
1. Glassfish executed by Netbeans response on this [ local address](http://localhost:4848/)
2. In menu Configurations select sub menu server-config 
3. Select sub menu Security and in this select sub menu Realms
4. Press button New under Realms title
5. Fill page input field by following data:
       1. Name: ldap-realm
       2. Class Name: com.sun.enterprise.security.auth.realm.ldap.LDAPRealm
       3. JAAS Context: ldapRealm
       4. Directory: ldap://127.0.0.1
       5. Base DN: dc=discworld
       6. Add property with name: group-search-filter and value member=%d
6. Press OK button to create new realm.

## Define groups to cover roles in Game
* developer - represents developer, QA or technical writer access into game system.
* god - represent players which become to be god in current word.
* player - represent normal players in world.
* guest - represent access for presentation, allow observe world.
