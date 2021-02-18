# Working with settings

Settings are parsed in the following order:

1. `appsettings.PgRoutiner.json` configuration file if exists.
2. `appsettings.json` configuration file if exists.
3. `appsettings.Development.json` configuration file if exists.
4. Command-line arguments if any.

- Command-line arguments will override anything in the `appsettings.Development.json` configuration file.
- `appsettings.Development.json` configuration file will override anything in the `appsettings.json` configuration file.
- `appsettings.json` configuration file will override anything in the `appsettings.PgRoutiner.json` configuration file.

Configuration files follow .NET JSON configuration schema and have the following basic form:

```JSON
{
  "ConnectionStrings": {
     // connection strings
  },

  "PgRoutiner": {
     // pgRoutiner settings
  }
}
```

To see current setting values at any time, type `pgroutiner -s` or `pgroutiner -settings`.

To see help on each setting at any time, type `pgroutiner -h` or `pgroutiner -help`.

## General settings

### `Connection`

- Name of the main database connection from the `ConnectionStrings` configuration section.
- Default is the first available connection from the `ConnectionStrings` configuration section if any.
- If the `ConnectionStrings` configuration section doesn't contain any valid PostgreSQL connections, the user will be prompted to enter data manually via console input.
- Command-line arguments: `-c NAME` or `--connection NAME`. Examples: 
```
$ pgroutiner -c myconnection
```
```
$ pgroutiner --connection myconnection
```
- Configuration example:
`"Connection": "MyConnection"`

### `Schema`

- Use only database schemas similar to the expression in this setting. 
- Expression is PostgreSQL "similar to" SQL regular expression See the [pattern matching](https://www.postgresql.org/docs/9.0/functions-matching.html).
- Default value is null, matches all schemas.
- Schemas staring with `pg_` and `information_schema` are ignored always.
- Command-line arguments: `-sch EXPRESSION` or `--schema EXPRESSION`. Examples: 
```
$ pgroutiner -sch myschema
```
```
$ pgroutiner --schema myschema
```
- Configuration example:
`"Schema": "MySchema"`

### `Execute`

- Executes the content of the SQL file on your connection. 
- If the file does not exist, executes an SQL command from the parameter with the `psql` command-line tool and displays the result.
- Default value is null, execution is disabled by the default.
- All file paths are relative to the current path.
- Command-line arguments: `-x FILE_OR_PSQL_COMMAND` or `--execute FILE_OR_PSQL_COMMAND`. Examples: 
- Execute the `myscript.sql`:
```
$ pgroutiner -x myscript.sql
```
- Select all data from `actor` table and display the results
```
$ pgroutiner -x "select * from actor"
```
- Describe table `actors` and display the results
```
$ pgroutiner -x "\d actor"
```
- Configuration examples:
`"Execute": "myscript.sql"`
`"Execute": "select * from actor"`
`"Execute": "\d actor"`

For more information on `psql` command see the official [documentation](https://www.postgresql.org/docs/9.2/app-psql.html).

### `Dump`

- Display content in the console output instead of execution or file creation, `true` or `false`.
- If set to `true`, each file will be dumped to the console instead of creating a new file.
- Also applies to file execution or command execution of SQL content.
- Default is `false`.
- Command-line arguments: `-d` or `--dump`. Examples: 
```
$ pgroutiner -d
```
```
$ pgroutiner --dump
```
- Configuration example:
`"Dump": true`

### `Overwrite`

- Should existing files be overwritten, `true` or `false`
- Default is `false`, files are not overwritten, existing files are skipped.
- Command-line arguments: `-ow` or `--overwrite`. Examples: 
```
$ pgroutiner -ow
```
```
$ pgroutiner --overwrite
```
- Configuration example:
`"Overwrite": true`

### `AskOverwrite`

- Force prompting the user with a question, should the existing file be overwritten: "File {file name} already exists, overwrite? [Y/N]", `true` or `false`.
- Default value is `false`, overwriting files doesn't prompt a question.
- This setting only takes effect if overwrite is set to `true`.
- Command-line arguments: `-aow` or `--ask-overwrite`. Examples: 
```
$ pgroutiner -aow
```
```
$ pgroutiner --ask-overwrite
```
- Configuration example:
`"AskOverwrite": true`

### `SkipIfExists`

- List of files that are skipped automatically always when overwrite is set to `true`.
- For example, that might be some source code files that are modified and you don't want to lose changes.
- Default is an empty list, no files are skipped.
- All paths are relative.
- Command-line arguments: `--skip-if-exists:INDEX NAME`. Example: 
```
$ pgroutiner --skip-if-exists:0 ./DataAcess/File1.cs --skip-if-exists:1 ./DataAcess/File2.cs
```
- Configuration example:
`"SkipIfExists": ["/DataAcess/File1.cs", "/DataAcess/File2.cs"]`

### `SkipUpdateReferences`

- When generating C# code files, don't update project references with required Nuget packages.
- Default is `false`, PgRoutines will ask is it ok to update project references for you.
- Command-line argument: `--skip-update-references`. Examples: 
```
$ pgroutiner --skip-update-references
```
- Configuration example:
`"SkipUpdateReferences": true`

### `Ident`

- Set the default number of indentation spaces for generated C# source code.
- Default is 4.
- Command-line argument: `--ident NUMBER`. Examples: 
```
$ pgroutiner --ident 2
```
- Configuration example:
`"Ident": 2`

### `PgDump`

- Default command for `pg_dump` PostgreSQL utility.
- Default value is `pg_dump`.
- Features like schema dump, data dump, object tree, and difference script are invoking this utility as an external process to produce the result.
- Command-line arguments: `-pgdump CMD` `--pgdump CMD`. Example: 
```
$ pgroutiner -pgdump ALTERNATIVE_ABSOLUTE_PATH_TO_PGDUMP
```
- Configuration example:
`"PgDump": "ALTERNATIVE_ABSOLUTE_PATH_TO_PGDUMP"`

### `PgDumpFallback`

- Fallback `pg_dump` command. Because server version from your connection and the version `pg_dump` utility must match in the major version.
- When those versions don't match, PgRoutiner will try to use `pg_dump` on an alternative location with the matching version.
- For windows, that might be `C:\Program Files\PostgreSQL\{0}\bin\pg_dump.exe` where format placeholder `{0}` is the major version number.
- For Linux, that might be `/usr/lib/postgresql/{0}/bin/pg_dump` where format placeholder `{0}` is major version number.
- When PgRoutiner falls back to this value, it will display a warning in the console.
- To remove this warning set this value of `PgDump` settings to correct the absolute path for `pg_dump`.

### `SourceHeader`

- Custom string message injected at the start of each generated source code file.
- Default value is `// <auto-generated />`
- Use null or empty to skip this.
- Use format placeholder `{0}` to insert the current timestamp.
- Command-line argument: `--source-header STRING`. Examples: 
```
$ pgroutiner --source-header "//MY HEADER"
```
- Configuration example:
`"SourceHeader": "//MY HEADER"`

## Routines data-access extensions code-generation settings

### `Routines`

- Run the routines data-access extensions code-generation.
- Default is `false`, code-generation doesn't start by the default.
- Command-line argument: `-r`, `--routines`. Examples: 
```
$ pgroutiner -r
```
```
$ pgroutiner --routines
```
- Configuration example:
`"Routines": true`

### `OutputDir`

- Output directory for the generated source code. 
- Default is `./DataAccess`.
- Empty or null value disables code generation.
- Non-existing directory is created.
- All paths are relative to the current directory.
- Command-line arguments: `-o DIR` or `--output DIR`. Examples: 
```
$ pgroutiner -o MyDataAccess
```
```
$ pgroutiner --output MyDataAccess
```
- Configuration example:
`"OutputDir": "MyDataAccess"`

### `Namespace`

- Nampescape for the generated source-code files. 
- Default value is the namespace for the .NET project from the current dir if any.
- If the project in current dir is not present, default is the current dir name.
- Command-line argument: --namespace NAME`. Example: 
```
$ pgroutiner --namespace CustomNamespace
```
- Configuration example:
`"Namespace": "CustomNamespace"`

### `NotSimilarTo`

- Include only routines that are NOT SIMILAR to the expression. 
- Default is null, expression matching is disabled.
- Expression is PostgreSQL "similar to" SQL regular expression See the [pattern matching](https://www.postgresql.org/docs/9.0/functions-matching.html).
- Command-line arguments: `-nst EXPRESSION` or `--not-similar-to EXPRESSION`. Examples: 
```
$ pgroutiner -nst pattern
```
```
$ pgroutiner --not-similar-to pattern
```
- Configuration example:
`"NotSimilarTo": "pattern"`

### `SimilarTo`

- Include only routines that are SIMILAR to the expression. 
- Default is null, expression matching is disabled.
- Expression is PostgreSQL "similar to" SQL regular expression See the [pattern matching](https://www.postgresql.org/docs/9.0/functions-matching.html).
- Command-line arguments: `-st EXPRESSION` or `--similar-to EXPRESSION`. Examples: 
```
$ pgroutiner -st pattern
```
```
$ pgroutiner --similar-to pattern
```
- Configuration example:
`"SimilarTo": "pattern"`

### `SkipSyncMethods`

- Do not generate the synchronous methods, `true` or `false`.
- Default is `false`, synchronous methods are generated by the default.
- Command-line arguments: `-ss`, `--skip-sync-methods`. Examples: 
```
$ pgroutiner -ss
```
```
$ pgroutiner --skip-sync-methods
```
- Configuration example:
`"SkipSyncMethods": true`

### `SkipAsyncMethods`

- Do not generate the asynchronous methods, `true` or `false`.
- Default is `false`, asynchronous methods are generated by the default.
- Command-line arguments: `-sa`, `--skip-async-methods`. Examples: 
```
$ pgroutiner -sa
```
```
$ pgroutiner --skip-async-methods
```
- Configuration example:
`"SkipAsyncMethods": true`

### `ModelDir`

- Set the custom dir for the generated output models. 
- Default is null, generated output models are embedded in the same source-code file with the extension method.
- All paths are relative to the current path.
- Command-line argument: `--model-dir DIR`. Examples: 
```
$ pgroutiner --model-dir MyModelDir
```
- Configuration example:
`"ModelDir": "MyModelDir"`

### `Mapping`

- Set the custom mapping type conversion between PostgreSQL types and C# types.
- Default mapping is defined in the following [source-code file](https://github.com/vb-consulting/PgRoutiner/blob/dev/PgRoutiner/Settings/DefaultTypeMapping.cs)
- Key is the name of the PostgreSQL type (either standard or UDT name) and value is the name of the C# type.
- Command-line argument: `--mapping:KEY VALUE`. Examples: 
```
$ pgroutiner --mapping:smallint int
```
- Configuration example:
`"Mapping": {"smallint": "int"}`
- Examples above show how to map PostgreSQL `smallint` to C# `int`, instead of `short`, which is the default.
- Configuration mapping `"Mapping": {"smallint": "int"}` will not override the default values, instead, these values will be merged.

### `CustomModels`

- Set the custom mapping of the generated output model names.
- Default names are:
    - When routine returns a table, it is that table name in the pascal case.
    - When routine returns a record, it is the routine name in the pascal case (with an additional number if there are multiple records from overloads).
- You can change the generated model names by setting this value.
- Command-line argument: `--custom-models:KEY VALUE`. Examples: 
```
$ pgroutiner --custom-models:User AppUser
```
- Configuration example:
`"CustomModels": {"User": "AppUser"}`
- Examples above show how to change generated model name `User` to different name `AppUser`.

### `UseRecords`

- Use records instead of classes for generated models (only C# 9), `true` or `false`.
- Default is `false`, classes are the default for all generated models.
- Command-line argument: `--use-records`. Examples: 
```
$ pgroutiner --use-records
```
- Configuration example:
`"UseRecords": true`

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

