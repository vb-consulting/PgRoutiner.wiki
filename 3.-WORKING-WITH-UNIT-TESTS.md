## Unit tests code-generation settings

### `UnitTests`

- Run the unit test code-generation.
- Default is `false`, code-generation doesn't start by the default.
- Command-line argument: `-ut`, `--unit-tests`. Examples:
```
$ pgroutiner -ut
```
```
$ pgroutiner --unit-tests
```
- Configuration example:
`"UnitTests": true`

Running the command will generate a new .NET5 C# project in a `UnitTestsDir` path, that will:
- Have following packages: `Microsoft.NET.Test.Sdk`, `xunit`, `xunit.runner.visualstudio`, `coverlet.collector`, `Npgsql`, `Norm.net`
-

### `UnitTestsDir`
### `UnitTestsAskRecreate`

