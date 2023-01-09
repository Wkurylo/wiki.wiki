## Run SQL on local machine and connect with MSSQL in docker

1.  **docker run -e 'ACCEPT_EULA=Y' -e 'MSSQL_SA_PASSWORD=YourStrong!Passw0rd' -p 1433:1433 -d xxxx/mssql/server:2019-latest**
2.  **connect to this MSSQL via Visual Studio Code**
* Install SQl Server as extensions in VSCode
* in VS Code: SQL Server
>  "+" Add Connection <br>
> localhost <br>
> SA <br>
> YourStrong!Passw0rd <br>
3. Create Dummy DB
> Right click on created connection and select "New Query" <br>
`CREATE DATABASE RandomDB;`<br>
`GO`
4. Your MSSQL running in docker is ready to deploy existing SQL project. <br>
5. Open in VS2022 Solution (.sln) file <br>
> In the Solution Explorer, right-click on the project and select "Properties" to open the project properties window. <br>
>  In the project properties window, navigate to the "Debug" tab <br>
> In the "Connection String" field, enter the connection string for your local SQL Server instance. The connection string should include the server name, database name (RandomDB), and authentication credentials (username and password). <br>
> In the Solution Explorer, right-click on the SQL project again and select "Rebuild". <br> 
Expected result:
![image](https://user-images.githubusercontent.com/24981564/210384865-372fd5c9-f921-4172-9f6a-eb55873de4eb.png)

> In the Solution Explorer, right-click on the SQL project again and select "Publish". <br>
> In the "Publish Database" window, select your local SQL Server instance as the target server, and choose the database you want to deploy to. <br>
> Click "Publish" to deploy the project to the local SQL Server instance <br>
6. SQL shall be deployed in your local MSSQL
![image](https://user-images.githubusercontent.com/24981564/210357668-461425a2-1882-4396-bef8-5e28bb0a530c.png)

**To be chosen approach: Powerscript - apparently works better with multiple tables and views and Liquirbase CLI**

# Liquirbase CLI 
### Documentation: [LINK](https://docs.liquibase.com/workflows/liquibase-community/existing-project.html)
## Generate changelog.yaml file
1. In Database folder run in Powershell: <br>

`$dbUrl = "jdbc:sqlserver://localhost:1433;databaseName=RandomDB;encrypt=false"` <br>

`liquibase.bat --driver=com.microsoft.sqlserver.jdbc.SQLServerDriver --classpath="C:\Users\wojciechpk\Downloads\sqljdbc_4.2\enu\jre8\sqljdbc42.jar" --changeLogFile="changelog.yaml" --url=$dbUrl --username="SA" --password="YourStrong!Passw0rd" generateChangeLog` <br>

## inspect SQL 

`liquibase.bat --driver=com.microsoft.sqlserver.jdbc.SQLServerDriver --classpath="C:\Users\wojciechpk\Downloads\sqljdbc_4.2\enu\jre8\sqljdbc42.jar" --changeLogFile="changelog.yaml" --url=$dbUrl --username="SA" --password="YourStrong!Passw0rd" changelog-sync-sql` <br>

## sync 

`liquibase.bat --driver=com.microsoft.sqlserver.jdbc.SQLServerDriver --classpath="C:\Users\wojciechpk\Downloads\sqljdbc_4.2\enu\jre8\sqljdbc42.jar" --changeLogFile="changelog.yaml" --url=$dbUrl --username="SA" --password="YourStrong!Passw0rd" changelog-sync` <br>

## Update Liquirbase

`liquibase.bat --driver=com.microsoft.sqlserver.jdbc.SQLServerDriver --classpath="C:\Users\wojciechpk\Downloads\sqljdbc_4.2\enu\jre8\sqljdbc42.jar" --changeLogFile="changelog.yaml" --url=$dbUrl --username="SA" --password="YourStrong!Passw0rd" update` <br>

# Powerscript

1. Get into Database folder as your WD
2. Create **database-changelog.yaml** with 1st line: "databaseChangeLog:" with files included.
3. Base on what is in create accordingly views.yaml, tables.yaml, schemas, etc

` ls . -Include tables -Attributes D -r | % { ls $_ } | % { Write-Host "- changeSet:` <br>
     `id: table:$($_.Name) ` <br>
     `author: autogen` <br>
     `changes:` <br>
         `- sqlFile:` <br>
             `endDelimiter: /` <br>
             `splitStatements: true` <br>
             `path: $('.' +$_.FullName.Replace((Get-Location).Path, ''))` <br>
             `relativeToChangelogFile:  true` <br>
`" } *> changeset_0.yaml` <br>

4. **schemas.yaml**, views.yaml, functions.yaml

` ls . -Include tables -Attributes D -r | % { ls $_ } | % { Write-Host "- changeSet:` <br>
     `id: table:$($_.Name) ` <br>
     `author: autogen` <br>
     `changes:` <br>
         `- sqlFile:` <br>
             `endDelimiter: /` <br>
             `splitStatements: true` <br>
             `path: $('.' +$_.FullName.Replace((Get-Location).Path, ''))` <br>
             `relativeToChangelogFile:  true` <br>
`" } *> schemas.yaml` <br>

5. Change CREATE VIEW for CREATE OR ALTER VIEW
6. Change CREATE FUNCTION for CREATE OR ALTER FUNCTIONS
7. `liquibase.bat --driver=com.microsoft.sqlserver.jdbc.SQLServerDriver --classpath="C:\Users\wojciechpk\Downloads\sqljdbc_4.2\enu\jre8\sqljdbc42.jar" --changeLogFile="database-changelog.yaml" --url=$dbUrl --username="SA" --password="YourStrong!Passw0rd" update` <br>