# Copilot Instructions for azure-logicapps-connector-sdk

## Overview

This repository contains the lightweight SDK for Azure Logic Apps connectors. Code must follow the team's coding conventions based on BPM repo standards.

### Azure SDK Guideline Compliance

This SDK selectively follows the [Azure SDK Design Guidelines for .NET](https://azure.github.io/azure-sdk/dotnet_introduction.html). Which guidelines are followed, which are intentionally skipped, and what is actively in progress is documented in [`docs/azure-sdk-guidelines.md`](docs/azure-sdk-guidelines.md).

**Before adding new public API surface, check that document.** Key intentional divergences to preserve:

- **No sync variants** — async-only API surface; adding sync overloads would contradict the deliberate Skip on guideline #5
- **`T` not `Response<T>`** — methods return the payload type directly, not wrapped in `Response<T>`; adding `Response<T>` wrappers is a deliberate Skip on guideline #7
- **`ETag` and URI properties stay `string`** — do not change to `ETag` or `Uri` types (deliberate Skips on guidelines #29/#30)

### Generated Connector Changes

Before reviewing or preparing changes under `src/**/Generated/`, read
[`docs/generated-contract.md`](../docs/generated-contract.md). Generated clients
must preserve the operation-rooted Swagger contract, including indirect discovery
references and every distinct reachable wire property.

- Never hand-edit generated clients. Fix the BPM CodefulSdkGenerator, regenerate,
    and keep the generator and SDK pull requests cross-linked.
- Generate from a pinned generator revision and pinned Swagger snapshot. Record
    both in the SDK pull request and verify the committed artifact matches that
    generation output.
- Do not add fields from orphaned Swagger definitions merely because a definition
    exists. Confirm the operation or supported metadata graph reaches it.
- Treat language-normalized names as a separate layer from wire identity. Case,
    punctuation, summaries, overrides, synthetic members, and model-factory
    parameter conversion must not silently drop distinct wire properties.
- Add focused wire serialization tests for collisions and semantic compilation
    tests when generated helper or factory signatures can collide. Syntax parsing
    alone does not catch duplicate C# parameters.
- For request serialization tests, resolve the operation's request schema in the
    pinned Swagger rather than inferring the wire shape from a similarly named
    response model. Use valid required nested fields and parameter formats, and
    assert the serialized request; a mocked success response alone proves little.
- Check that the exact generator commit used for regeneration landed in BPM
    `master`. A PR can be merged before later commits reach its source branch;
    those later commits need a separate upstream PR even if downstream clients
    were already generated from them.
- For shared naming or reachability changes, run a same-revision catalog sweep and
    document the full blast radius before choosing a narrow demonstration client.

### Public Release Notes and PR Descriptions

- In new or edited entries in public `CHANGELOG.md` and `release_notes.md`,
    describe the customer-visible change and link public issues or documentation
    when useful. Do not link internal AzureUX-BPM repositories or PRs there;
    record generator commits, pinned Swagger hashes, and internal PR links in
    the GitHub PR description for reviewers instead. Leave unrelated historical
    entries alone.
- If an entry appears in both release files, keep its content consistent and
    check both files before submitting the PR.
- Packaging includes the newest versioned section from `release_notes.md` and
    adds a tag link for public releases. Pack fails if the final notes exceed
    NuGet.org's 35,000-character limit. Use absolute HTTPS documentation links,
    preferably pinned to the release tag, in both mirrored entries; reject
    repository-relative links in the packaged notes.
- Preserve existing versioned sections when cutting `release_notes.md`. Compare
    the historical suffix with the base revision, allowing only deliberate,
    documented corrections such as moving an entry to its actual release.
    Check current-section parity separately from historical preservation.
- Submit PR descriptions as multiline Markdown using `gh pr create --body-file`
    for new PRs or `gh pr edit --body-file` for updates. Read the body back from
    GitHub; PowerShell can flatten line breaks when CLI output is captured without
    preserving it as one string.

## Quick Reference: Coding Style Rules

### File Structure

```csharp
//------------------------------------------------------------
// Copyright (c) Microsoft Corporation.  All rights reserved.
//------------------------------------------------------------

using System;
using System.Collections.Generic;
using Azure.Connectors.Sdk;

namespace Azure.Connectors.Sdk
{
    public class YourClass
    {
    }
}
```

**Rules:**

- Copyright header: Use `//----` (4 dashes) format with double space before "All rights reserved"
- Usings OUTSIDE namespace (standard C# convention)
- Usings sorted: System.* first, then alphabetically
- No empty lines between using groups

### Naming and Qualification

| Element | Rule | Example |
|---------|------|---------|
| Static members | Qualify with class name | `MyClass.StaticMethod()` |
| Instance members | Qualify with `this.` | `this.instanceField` |
| Private fields | Use `_camelCase` | `private readonly string _connectionString;` |
| Constants | Qualify with class name | `MyClass.DefaultTimeout` |
| Local variables | Use complete English terms | `parameter` not `p`, `method` not `m` |
| Lambda parameters | Use descriptive names | `methods.Where(method => ...)` not `m => ...` |

**Variable naming rules:**

- Use complete, unabbreviated English terms for all identifiers
- No single-letter variable names, even in lambdas (use `arg`, `item`, `method`, `parameter`)
- No placeholder names (`blah`, `foo`, `temp`, `x`) — always use meaningful names

### File Organization

**One type per file:**

- Declare only one class, struct, enum, or interface per file
- File name must match the type name
- Exception: Nested types (e.g., private helper classes) are allowed within the containing type

### Async/Await Format

**ALWAYS use this multi-line format:**

```csharp
var result = await this.httpClient
    .GetAsync(requestUri)
    .ConfigureAwait(continueOnCapturedContext: false);
```

**Rules:**

- Period on NEW line, not end of previous line
- Arguments indented ONE level (4 spaces)
- ALWAYS use `ConfigureAwait(continueOnCapturedContext: false)` with explicit parameter name
- Exception: Skip await for lone return statement (unless inside `using` block)

**DO NOT:**

```csharp
// Wrong: ConfigureAwait without named parameter
.ConfigureAwait(false);

// Wrong: Method call on same line as object
var result = await this.httpClient.GetAsync(requestUri)
    .ConfigureAwait(continueOnCapturedContext: false);

// Wrong: Dot at end of line
var result = await this.httpClient.
    GetAsync(requestUri);
```

### Method Calls with Multiple Parameters

**Single line** if all parameters fit:

```csharp
this.DoSomething(param1, param2);
```

**Boolean parameters MUST always use named arguments:**

```csharp
// Correct
IdentifierNormalizer.Normalize(name, isVariableName: true);
this.CreateNode(schema, isRequired: false);

// Wrong - unnamed boolean is ambiguous
IdentifierNormalizer.Normalize(name, true);
this.CreateNode(schema, false);
```

**Multi-line with named parameters:**

```csharp
return await this
    .ProcessRequestAsync(
        requestUri: uri,
        content: payload,
        cancellationToken: cancellationToken)
    .ConfigureAwait(continueOnCapturedContext: false);
```

**Rules:**

- Method name on new line after object
- Each parameter on its own line with name
- Opening paren stays with method name
- Closing paren aligns with parameter indent

### Comments

**Inline comments - use NOTE format:**

```csharp
// NOTE(username): Explanation of why this code exists.
var result = DoSomething();
```

**Rules:**

- Empty line ABOVE comment (unless first line in block)
- NO empty line between comment and code it describes
- Prefix: `// NOTE(username):` where username is your GitHub username
- Do NOT comment on the 'what' unless the code is obscure; instead comment on the 'why' when appropriate

**XML documentation - required for all public APIs:**

```csharp
/// <summary>
/// Processes the incoming request and returns the result.
/// </summary>
/// <param name="request">The request to process.</param>
public async Task<Response> ProcessAsync(Request request)
```

**Rules:**

- End descriptions with period
- Do NOT document return values (`<returns>` tag)
- Use `<see cref="ClassName"/>` for type references

### Exception Handling

```csharp
try
{
    await this
        .DoWorkAsync()
        .ConfigureAwait(continueOnCapturedContext: false);
}
catch (SpecificException ex)
{
    this.logger.LogError(ex, "Failed: '{Message}'.", ex.Message);
    throw;
}
catch (Exception ex) when (!ex.IsFatal())
{
    throw new InvalidOperationException(message: "Operation failed.", innerException: ex);
}
```

**Rules:**

- Exception variable name: `ex` (not `exception`)
- Use exception filter `when (!ex.IsFatal())` for general catches to avoid catching fatal exceptions
- Wrap inserted values in single quotes in error messages
- End error messages with period
- **All exceptions must have descriptive messages** — never throw exceptions without context

**DO:**

```csharp
throw new ArgumentException(message: "Parameter 'connectionId' cannot be null or empty.", paramName: nameof(connectionId));
throw new InvalidOperationException(message: $"Operation '{operationId}' is not supported.");
```

**DO NOT:**

```csharp
throw new ArgumentException();  // No message
throw new InvalidOperationException("error");  // Non-descriptive
```

### String Comparison

**ALWAYS use StringComparison:**

```csharp
// Correct
string.Equals(str1, str2, StringComparison.OrdinalIgnoreCase)
str.StartsWith(prefix, StringComparison.Ordinal)
```

**DO NOT:**

```csharp
str1 == str2
str1.Equals(str2)
```

### Spacing and Braces

**Empty line after closing brace:**

```csharp
if (condition)
{
    DoSomething();
}

DoSomethingElse();  // Empty line above
```

**NO empty line before closing brace:**

```csharp
// Wrong
if (condition)
{
    DoSomething();

}
```

**Switch statements - empty line between cases:**

```csharp
switch (value)
{
    case "A":
        HandleA();
        break;

    case "B":
        HandleB();
        break;

    default:
        throw new InvalidOperationException();
}
```

### Variable Declaration

**Use `var` when type is obvious:**

```csharp
var items = new List<string>();
var response = await this.GetResponseAsync();
```

**Use explicit type for null initialization:**

```csharp
byte[] buffer = null;  // Not: var buffer = (byte[])null;
```

### Ternary Operators

**Put `?` and `:` at START of new line:**

```csharp
var result = condition
    ? valueIfTrue
    : valueIfFalse;
```

### Logical Operators

**Put `||` and `&&` at END of line:**

```csharp
if (string.IsNullOrEmpty(value1) ||
    string.IsNullOrEmpty(value2) ||
    string.IsNullOrEmpty(value3))
```

**Return statements - first condition on new line:**

```csharp
return
    string.IsNullOrEmpty(value1) ||
    string.IsNullOrEmpty(value2);
```

### Access Modifiers

**ALWAYS explicit - order: access, static, readonly, other:**

```csharp
public static readonly string DefaultValue = "default";
private readonly ILogger _logger;
internal async Task ProcessAsync()
```

### Class Layout Order

1. Constants
2. Static fields
3. Instance fields
4. Constructors
5. Properties
6. Public methods
7. Internal methods
8. Private methods

Within each group: public → internal → private

## Patterns to Avoid

| Anti-Pattern | Correct Pattern |
|--------------|-----------------|
| `.Result` on Task | `await task.ConfigureAwait(continueOnCapturedContext: false)` |
| `.Wait()` on Task | `await task.ConfigureAwait(continueOnCapturedContext: false)` |
| `Task.Run()` for I/O | `await` the async method directly |
| `new Exception("msg.")` | `new SpecificException(message: "msg.")` |
| Magic numbers | Named constants (e.g., `MyClass.DefaultTimeoutSeconds`) |
| Magic strings (e.g., `"type"`, `"object"`) | Named constants (e.g., `SchemaPropertyNames.Type`) |
| `[0]` or `.First()` | `.Single()` (or `.SingleOrDefault()` + explicit validation) |

## Testing

```csharp
[TestMethod]
public async Task MethodName_Scenario_ExpectedResult()
{
    // Arrange
    var input = CreateTestInput();

    // Act
    var result = await this.service
        .ProcessAsync(input)
        .ConfigureAwait(continueOnCapturedContext: false);

    // Assert
    Assert.IsNotNull(result);
}
```

**Rules:**

- Test method naming: `MethodName_Scenario_ExpectedResult`
- Use async/await, never `.Result`
- Use `ConfigureAwait(continueOnCapturedContext: false)` in tests too

## Git Workflow

- Branch naming: `feature/description`, `fix/description`, `docs/description`
- Never push directly to main
- Always create PR for review
- Open PRs from Azure-owned head branches, not private fork branches. The `main` ruleset requires CodeQL/code-quality analysis, and private fork PRs may not receive the required analyses.
- Before opening a PR, push the local branch to the remote that points at `Azure/Connectors-NET-SDK` (commonly `origin`, but `upstream` in many fork-based clones) and use the resulting Azure-owned branch as the PR head.
- If a branch was accidentally pushed to a private fork, push the same commits to an `Azure/Connectors-NET-SDK` branch and recreate the PR from that Azure-owned head branch before requesting review.

## Adding a New Connector

See [GENERATION.md](../GENERATION.md) for how to run the CodefulSdkGenerator.

### Steps

1. Generate: `LogicAppsCompiler.exe <outputDir> unused --directClient --connectors=<connectorName>`
2. Copy generated `{Connector}Extensions.cs` to `src/Azure.Connectors.Sdk/Generated/`
3. Update `ConnectorNames.cs` — add constant in alphabetical order
4. Update `ManagedConnectors.cs` — add entry in alphabetical order
5. Add unit tests following existing pattern (constructor, dispose, mocked API, error handling, serialization round-trips)
6. Run all tests: `dotnet test` must pass with zero failures
   - `ConnectorNames_AllConstantsAreRegistered` test validates sync between ConnectorNames and ManagedConnectors
7. Update the validated connectors table in `README.md`
8. Update the connector names list in `.github/skills/connection-setup/SKILL.md`
9. Update `CHANGELOG.md` under `## [Unreleased]` / `### Added`

### PR checklist for new connector PRs

A complete PR for adding connector client(s) must include:

| File | Change |
|------|--------|
| `src/.../Generated/{Connector}Extensions.cs` | Generated code from CodefulSdkGenerator (never hand-edit) |
| `src/.../ConnectorNames.cs` | New constant(s) in alphabetical order |
| `src/.../ManagedConnectors.cs` | New registration(s) in alphabetical order |
| `tests/.../{Connector}ClientTests.cs` | Unit tests: constructor, dispose, mocked API, error, serialization |
| `README.md` | Connector count updated + new row(s) in validated connectors table |
| `.github/skills/connection-setup/SKILL.md` | Connector API name added to supported names list |
| `CHANGELOG.md` | Entry under `## [Unreleased]` / `### Added` |

**Verification before opening PR:**

```powershell
dotnet build --nologo      # 0 errors, 0 warnings
dotnet test --nologo       # all tests pass (including ConnectorNames_AllConstantsAreRegistered)
dotnet format --verify-no-changes  # clean formatting
```

## Releasing a New Version

The NuGet package version is defined in `eng/build/Version.props` (`VersionPrefix` + `VersionSuffix`). The ADO pipeline infrastructure handles building, signing, and publishing.

### Pipeline architecture

Three pipelines run in sequence in `azfunc/internal`:

| Pipeline | ID | Trigger | Purpose |
|----------|-----|---------|----------|
| `connectors-sdk.code-mirror` | 1717 | Auto on `release/*`, `v*` tags pushed to GitHub | Mirrors GitHub → internal ADO repo |
| `connectors-sdk.official` | 1718 | Auto after mirror lands (on `release/*`, `v*` tags) | Builds, tests, signs, produces `.nupkg` artifact |
| `connectors-sdk.release` | 1719 | **Manual** — run after `connectors-sdk.official` succeeds | Downloads artifact, validates, publishes to nuget.org |

### Version suffixes and `PublicRelease`

The build appends suffixes based on context (see `eng/build/Version.targets` and `eng/build/Release.props`):

| Build source | `PublicRelease` | Package version example |
|--------------|----------------|------------------------|
| `refs/tags/v*` | `true` | `0.10.0-preview.1` (clean) |
| `refs/heads/release/*` | `true` | `0.10.0-preview.1` (clean) |
| Any other CI build | `false` | `0.10.0-preview.1.ci.26261.7` (has `.ci.` suffix) |
| Local dev | N/A | `0.10.0-preview.1.dev` |

**Only clean packages (no `.ci.`/`.dev.`/`.pr.` suffix) pass the release pipeline validation gate.**

### Release steps

> **Principle: PR-first, then tag.** All release changes (version bump, changelog cut, release notes)
> must land on `main` through a reviewed PR before tagging. The tag is created on the merged main
> commit — never on a branch with unreviewed changes. This is enforced by the `validate-release-tag`
> GitHub Actions workflow, which fails if a `v*` tag points to a commit not on `main`.

1. **PR the release prep to main:**
   - Create a branch (e.g., `release/v{version}`) with version bump in `Version.props`, finalized `CHANGELOG.md`, updated `release_notes.md`, and `README.md` connector count/table if needed
   - Open a PR targeting `main`, get it reviewed and merged
   - The PR ensures all release metadata changes go through code review

2. **Pull the merged main and tag it:**

   ```powershell
   git checkout main && git pull origin main
   git tag v{version}
   git push origin v{version}
   ```

3. **Create GitHub Release:**

   ```powershell
   gh release create v{version} --title "v{version}" --prerelease --notes "..."
   ```

4. **Wait for pipelines:**
   - `code-mirror` (1717) completes for the tag
   - `connectors-sdk.official` (1718) runs automatically from the tag — verify it produced a clean `.nupkg` (no `.ci.` suffix)
   - If the tag build is not the latest, re-queue it: `az pipelines run --org "https://dev.azure.com/azfunc" --project "internal" --id 1718 --branch "refs/tags/v{version}"`

5. **Run the release pipeline from `main`:**

   ```powershell
   az pipelines run --org "https://dev.azure.com/azfunc" --project "internal" --id 1719 --branch "main" --parameters "isReleaseBranchOrTag=True" "publishToNugetOrg=True" --output json | ConvertFrom-Json | Select-Object id, status
   ```

   The release pipeline picks up the **latest** `connectors-sdk.official` artifact. It must be the clean tag build.

6. **Approve the release gate** (see the pipeline's environment approval check for the current approvers list)

### Release integrity enforcement

The `validate-release-tag` workflow (`.github/workflows/validate-release-tag.yml`) runs on every `v*` tag push and verifies the tagged commit is reachable from `main`. If someone tags a branch with unreviewed changes, the workflow **fails** and creates a GitHub issue alerting maintainers.

This closes the gap where unreviewed code could be tagged, built, signed, and published to nuget.org with only the release pipeline's environment approval as a gate.

### Critical: release pipeline must run from `main`

**DO:** `az pipelines run ... --branch "main" --parameters "isReleaseBranchOrTag=True" "publishToNugetOrg=True"`

**DO NOT:** `az pipelines run ... --branch "release/v{version}"` or `--branch "refs/tags/v{version}"` — these fail with 0 timeline records (template validation failure).

The release pipeline's `self` repo reference doesn't resolve on tag refs, and running from `release/*` branches silently picks up the wrong artifact. The proven pattern (verified across v0.8.0, v0.9.0, v0.10.0) is to **always run from `main`**.

### GitHub authentication for push

The `Azure/Connectors-NET-SDK` repo requires a personal GitHub account with push access to the Azure org (not an EMU `*_microsoft` account). If push fails with 403:

```powershell
gh auth status                      # check which account is active
gh auth switch --user <personal>    # switch to the account with push access
git push origin release/v{version}
git push origin v{version}
```
