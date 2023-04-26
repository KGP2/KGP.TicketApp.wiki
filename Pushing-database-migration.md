# Add migration
In root folder of the solution run command:

`dotnet ef migrations add MeaningfulMigrationName --project KGP.TicketApp.Backend`

where *MeaningfulMigrationName* is your migration name.

# Apply migration
Then, if it succeeds, run:

`dotnet ef migrations add MeaningfulMigrationName--project KGP.TicketApp.Backend`


# Install tool
If you don't have the required tool installed, try running command:

`dotnet tool restore`