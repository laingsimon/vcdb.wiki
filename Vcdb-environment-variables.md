Vcdb does not use environments variables itself, all settings are managed via the command line interface and options.

However, to provide greatest flexibility and control, the integration testing framework uses environment variables to manage the testing cycle. The variables are defined below, all are optional.

#### `Vcdb_<product>_ConnectionString`: string, default = null
A connection string for the given database product. If not provided the `FallbackConnectionString` on the relevant `IDatabaseProduct` will be used. This typically will be a connection string to a docker instance of the database server.

E.g. `Vcdb_SqlServer_ConnectionString=server=localhost;user id=sa;password=vcdb_2020`

#### `Vcdb_<product>_UseLocalDatabase`: bool, default = false
Controls whether docker should be started and the relevant container started for the given product. By default vcdb will start all database products defined in the `docker-compose.yml` file within the integration tests folder. Use this setting to manually manage the server vcdb should use.

This requires that `Vcdb_<product>_ConnectionString` is also set, or a local database with the default configured username and password can be used.

E.g. `Vcdb_SqlServer_UseLocalDatabase=true`

#### `Vcdb_Blacklisted_DatabaseVersions` : string[], default = empty

A comma delimited list of database names or database versions that should be excluded from integration tests.

E.g. `Vcdb_Blacklisted_DatabaseVersions=SqlServer,MySql^8`