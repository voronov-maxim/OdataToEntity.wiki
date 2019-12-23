```cs
var dataAdapter = new OeEfCoreDataAdapter<OrderContext>(OrderContextOptions.Create(true));
var generator = new OeJsonSchemaGenerator(dataAdapter.BuildEdmModel());
using (var utf8Json = new MemoryStream())
{
    generator.Generate(utf8Json);
    utf8Json.Position = 0;
    Console.WriteLine(new StreamReader(utf8Json).ReadToEnd());
}
```