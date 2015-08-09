# Postgresql JDBC driver installation
1. Download Postgresql [JDBC41 Postgresql Driver](https://jdbc.postgresql.org/download.html)
2. Copy downloaded file into ${GLASFISH_HOME}/domains/${domain used for deployment of application}/lib
3. Restart Glassfish to load jar with driver

# Create JDBC Connection Pool
This steps are expecting there is Postgresql database running on loop back address and using default port for listening to connection. Postgresql also must contains database owned by user discworld with name DiscWorldDB. Postgresql must allow log in for users with different user name than system (no ident authentication for loop back address)
## By using Web Admin UI 
1. Glassfish executed by Netbeans response on this [ local address](http://localhost:4848/)
2. In menu Resources/JDBC select sub menu JDBC Connection Pools 
3. Click to button New under Pools title
4. Fill first page of wizard by following data:
       1. Pool Name: Postgresql Pool
       2. Resource Type: javax.sql.DataSource
       3. Database Driver Vendor: Postgresql 
5. Press next button to move into second page of wizard
6. Clean up all Additional Properties in bottom of page
7. Create new additional properties with following names and values:
       1. URL: jdbc:postgresql://127.0.0.1:5432/DiscWorldDB
       2. password: 123456
       3. user: discworld
8. Click to finish button to create new connection pool. 
# Create JDBC Resources
1. In menu Resources/JDBC select sub menu JDBC Resources 
2. Click to button New under Resources title
3. Fill first page of wizard by following data:
       1. JNDI Name: jdbc/discworld
       2. Pool Name: Postgresql Pool
4. Click to ok button to create new resource
