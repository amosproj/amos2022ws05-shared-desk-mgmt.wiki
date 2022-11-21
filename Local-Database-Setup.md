The database schema is completely defined in the backend. The entities folder inside the backend defines all Entities and Relations between them.
Using dotnet-ef we are now able to update the database regarding the schema in the backend. The backend is the single point of truth.

After adding, deleting or modifying an entity inside the entities folder, a new Migrations must be created.
For that the following command needs to be executed:
```bash
dotnet ef migrations add [NAME OF THE MIGRATIONS]
```

The name of the migrations should be a short label for the changes made. For example: AddUserRoles

Now a new migrations is added to the Migrations folder. Every migrations needs to be commited to the git, so everyone else can also update their database.

To update the database now, we need to execute the following command:
```bash
dotnet ef database update
```

That updates the local database by comparing the current state the database is in with the migrations inside the Migrations folder.