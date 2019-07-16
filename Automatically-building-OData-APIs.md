For create server from only connection string, add reference to project \source\OdataToEntity.EfCore.DynamicDataContext

* Sql Server
```cs
public void Configure(IApplicationBuilder app)
{
    var optionsBuilder = new DbContextOptionsBuilder<DynamicDbContext>();
    optionsBuilder = optionsBuilder.UseSqlServer("Server=.\\sqlexpress;Initial Catalog=OdataToEntity;Trusted_Connection=Yes;");
    using (ProviderSpecificSchema providerSchema = new SqlServerSchema(optionsBuilder.Options))
        app.DynamicMiddleware("/api", providerSchema, null);
    app.UseMvcWithDefaultRoute();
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
    app.UseMvcWithDefaultRoute();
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
    app.UseMvcWithDefaultRoute();
}
```
Example implementation http server - \test\OdataToEntity.Test.DynamicDataContext.AspServer  
Solution file - \sln\OdataToEntity.Test.DynamicDataContext.sln
