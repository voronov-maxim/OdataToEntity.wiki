For create server from only connection string, add reference to project \source\OdataToEntity.EfCore.DynamicDataContext

* Sql Server
```cs
public void Configure(IApplicationBuilder app)
{
    var optionsBuilder = new DbContextOptionsBuilder<DynamicDbContext>();
    optionsBuilder = optionsBuilder.UseSqlServer("Server=.\\sqlexpress;Initial Catalog=OdataToEntity;Trusted_Connection=Yes;");
    using (ProviderSpecificSchema providerSchema = new SqlServerSchema(optionsBuilder.Options))
        app.DynamicMiddleware("/api", providerSchema, null);
}
```
* PostgreSql
```cs
public void Configure(IApplicationBuilder app)
{
    var optionsBuilder = new DbContextOptionsBuilder<DynamicDbContext>();
    optionsBuilder = optionsBuilder.UseNpgsql("Host=localhost;Port=5432;Database=OdataToEntity;Pooling=true;User Id=mvoronov");
    using (ProviderSpecificSchema providerSchema = new PostgreSqlSchema(optionsBuilder.Options))
        app.DynamicMiddleware("/api", providerSchema, null);
}
```
* MySql
```cs
public void Configure(IApplicationBuilder app)
{
    var optionsBuilder = new DbContextOptionsBuilder<DynamicDbContext>();
    optionsBuilder = optionsBuilder.UseMySql("server=localhost;database=dbo;user=root;password=123456");
    using (ProviderSpecificSchema providerSchema = new MySqlSchema(optionsBuilder.Options))
        app.DynamicMiddleware("/api", providerSchema, null);
}
```
Example implementation http server - \test\OdataToEntity.Test.DynamicDataContext.AspServer  
Solution file - \sln\OdataToEntity.Test.DynamicDataContext.sln

Http server configuration is done through the [appsettings.json](https://github.com/voronov-maxim/OdataToEntity/blob/master/test/OdataToEntity.Test.DynamicDataContext.AspServer/appsettings.json) file.
```json
  "OdataToEntity": {
    "BasePath" :  "api",
    "Provider": "sqlserver",
    "ConnectionString": "Server=.\\sqlexpress;Initial Catalog=OdataToEntity;Trusted_Connection=Yes;",
    "UseRelationalNulls": true,
    "InformationSchemaMappingFileName": "InformationSchemaMapping.json"
  }
```
"BasePath" - base path in the server URL.  
"Provider" - database type, possible values mysql, postgresql, sqlserver.  
"ConnectionString" - connection string to the database.  
"UseRelationalNulls" - indicates whether or not to use relational database semantics when comparing null values.  
"InformationSchemaMappingFileName" - custom mapping the database to the OData schema.

For additional customization of tables and foreign keys names, used [InformationSchemaMapping.json](https://github.com/voronov-maxim/OdataToEntity/blob/master/test/OdataToEntity.Test.DynamicDataContext.AspServer/InformationSchemaMapping.json) file is a serialized class [InformationSchemaMapping](https://github.com/voronov-maxim/OdataToEntity/blob/master/source/OdataToEntity.EfCore.DynamicDataContext/InformationSchema/TableMapping.cs).