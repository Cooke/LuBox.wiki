**Call CLR Objects**
```csharp
var scriptEngine = new LuScriptEngine();
dynamic environment = scriptEngine.CreateStandardEnvironment();

environment.myVariable = "Hello";
scriptEngine.Execute("myVariable = myVariable:ToUpper()", environment);

Console.WriteLine(environment.myVariable);  // Output: HELLO
```