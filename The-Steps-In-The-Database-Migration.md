## When should we add the migration to database
1. The database models have updated or changed.

## How to migrate the database after the models updated
1. Go to the toolbar of Visual Studio and look for `Tools` option.
2. Click on the `Tools`, expand the `NuGet Package Manager` and Click on the `Package Manager Console`.
 
   ![image](https://github.com/kevinboon3288/cheque-writer/assets/38966644/594664e3-96de-4160-bf3b-6c36f158eb36)

3. Once the Package Manager Console is opened, switch the default project to `DataService`

   ![image](https://github.com/kevinboon3288/cheque-writer/assets/38966644/012cfbd1-3d5f-4aab-8f3b-309a3f78590f)

4. Right-click the DataService project and set it as the Startup project.

   ![image](https://github.com/kevinboon3288/cheque-writer/assets/38966644/51bef2fd-2be5-42b6-89fe-c338ceb4d318)

5. Enter this command to add the new migration.
   > `add-migration [title] -Context ChequeWriterDbContext -Args "Host=localhost;Database=cheque-writer-ui;Username=postgres;Password=postgres"`
6. Enter this command to update the database based on the migration files.
   > `update-database [title] -Context ChequeWriterDbContext -Args "Host=localhost;Database=cheque-writer-ui;Username=postgres;Password=postgres"`
7. Access to PgAdmin and check the cheque-writer-ui database whether it existed and the new updated on the database models changes.