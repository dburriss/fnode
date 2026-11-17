# Use Fnode under Fable

How-to guide. For where the targets differ, see [`fable-notes.md`](fable-notes.md).

`Fnode` compiles with [Fable](https://fable.io) 5.21.0 to JavaScript and Python from the same source. Each package
ships its F# sources and a project file under `fable/`, so a plain package reference is enough:

```xml
<PackageReference Include="Fnode.Core" Version="x.y.z" />
```

```bash
dotnet fable MyApp.fsproj --lang js
dotnet fable MyApp.fsproj --lang python   # then: pip install fable-library==<your Fable version>
```

`Fnode.Json` and `Fnode.Yaml` work the same way: reference the package you need.
