For the Entity Framework Core provider used more deep cached queries, cache value is a delegate accepting the data context and returning the query result. This allows to exclude the stage of building the data query itself (*IQueryable*). To use this feature, you need to use the constructor *OeEfCoreDataAdapter(DbContextOptions options, Cache.OeQueryCache queryCache)*.
For use pooling (*DbContextPool*) in Entity Framework Core create instance *OeEfCoreDataAdapter* use constructor with *DbContextOptions* parameter.
```c#
//Create adapter data access, where OrderContext your DbContext
var dataAdapter = new OeEfCoreDataAdapter<Model.OrderContext>(Model.OrderContext.CreateOptions());
```