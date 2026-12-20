# CLAUDE.md

Guidance for working in this repository. Before changing code, read [CONTRIBUTING.md](CONTRIBUTING.md) (build, pack, pull requests) and [docs/dotnet-conventions.md](docs/dotnet-conventions.md) (C# and tests). Usage and the naming convention: [README.md](README.md).

## Architecture — runtime + bundled generator, one package

- **`CCSWE.Avalonia.ViewLocator`** (runtime): the public `GenerateViewLocatorAttribute` / `ViewAttribute` and the static
  `ViewLocatorResolver` (the shared `Build` logic). References `Avalonia` only. This project IS the NuGet package
  and **bundles the generator dll as an analyzer** (`analyzers/dotnet/roslyn4.8/cs`).
- **`CCSWE.Avalonia.ViewLocator.Generator`** (netstandard2.0): the `IIncrementalGenerator`. Roslyn-only (no
  Avalonia reference — it checks for `Avalonia.Controls.Control` via the semantic model).

**No base class is imposed on the consumer.** The generator emits the entire `IDataTemplate` (interface + ctor +
`Build`/`Match`/`GetViewType`) into the consumer's `partial` class — adding only the interface, never a base
class — so the consumer keeps their inheritance slot. Shared logic lives in `ViewLocatorResolver` (a static), not
a base. The map is `typeof(...) == typeof(...)` (AOT/trim-safe); view resolution is `IServiceProvider.GetService`.

## Source-generator conventions (mirrors viceroypenguin's Immediate.*)

- Generator targets **netstandard2.0**, `IsRoslynComponent=true`, `EnforceExtendedAnalyzerRules=true`,
  `IncludeBuildOutput=false`, `IsPackable=false`. Pin `Microsoft.CodeAnalysis.CSharp` **4.8.0** (`PrivateAssets=all`)
  — building against newer Roslyn than the host IDE makes the analyzer silently not load; the
  `analyzers/dotnet/roslyn4.8/cs` pack folder matches the pin. `Microsoft.CodeAnalysis.Analyzers` lints the generator.
  `Meziantou.Polyfill` enables modern C# on netstandard2.0.
- Pipeline: `ForAttributeWithMetadataName` targets + a `CompilationProvider.Select` that resolves the assembly
  once into an equatable model (`record`s of `string`/`bool`/`EquatableReadOnlyList<T>`, never
  `ISymbol`/`Compilation`); `.WithTrackingName(...)` per step; emit with a `StringBuilder`.
- The runtime/package bundles the analyzer via `<ProjectReference … OutputItemType="Analyzer"
  ReferenceOutputAssembly="false" />` + a `<None Include="…Generator.dll" Pack="true"
  PackagePath="analyzers/dotnet/roslyn4.8/cs" />`.

## Dependencies and publishing

- `Microsoft.CodeAnalysis.CSharp` is pinned to the 4.8 host floor in the generator; the test project raises it with `VersionOverride` to exercise newer Roslyn. Dependabot ignores the package.
- `Microsoft.Extensions.*` (the Sample's DI) stays on the target framework's .NET major (10); Dependabot ignores its majors.
- Build the solution before packing: the package picks up the generator's DLL from its `bin` folder.
- Versions come from Nerdbank.GitVersioning (`version.json`). The major tracks the Avalonia major; minor and patch are the library's own.
- A push to `master` publishes to NuGet.org when it changes `src` (test projects excluded), a `Directory.*.props`, `version.json` or `global.json`. The workflow is `.github/workflows/dotnet-build-library.yml`.

## Testing

- Generator tests go through `GeneratorTestHelper.Run`: runs the `CSharpGeneratorDriver`, asserts the generated
  code compiles, and asserts the `ViewLocatorTargets` and `ViewLocatorMappings` steps stay cached across an
  unrelated edit. Snapshot emitted source with **Verify** (`Verify.NUnit` + `Verify.SourceGenerators`); assert
  diagnostics inline by id (`driver.DiagnosticIds()`). `.verified.*` snapshots are committed under `Snapshots/`,
  `*.received.*` git-ignored; `AutoVerify(includeBuildServer: false)` auto-accepts locally but fails on CI.
- Verify.NUnit's implicit `using static VerifyNUnit.Verifier` is removed in the test csproj, because it shadows NUnit's `Throws`.
- Coverage uses `coverlet.collector` with `src/coverage.runsettings`, which excludes test and generated code.
