# .NET 10.0 Upgrade Plan - MdbReader Solution

## Table of Contents

- [Executive Summary](#executive-summary)
- [Migration Strategy](#migration-strategy)
- [Detailed Dependency Analysis](#detailed-dependency-analysis)
- [Project-by-Project Plans](#project-by-project-plans)
- [Package Update Reference](#package-update-reference)
- [Breaking Changes Catalog](#breaking-changes-catalog)
- [Testing & Validation Strategy](#testing--validation-strategy)
- [Risk Management](#risk-management)
- [Complexity & Effort Assessment](#complexity--effort-assessment)
- [Source Control Strategy](#source-control-strategy)
- [Success Criteria](#success-criteria)

## Executive Summary

### Scenario Description

Upgrade the MdbReader solution from .NET 6/7/8 to .NET 10.0 (Long Term Support). This upgrade targets all 6 projects in the solution, including multi-targeted class libraries that will add .NET 10.0 to their existing target frameworks.

### Scope

**Projects Affected:** 6 projects
- **Library Projects (3):**
  - `src\MdbReader\MdbReader.csproj` - Multi-targeted core library
  - `src\JsonModel\JsonModel.csproj` - Multi-targeted JSON model library
  - `samples\MdbCreateJson\MdbCreateJson.csproj` - Sample application
  
- **Test Projects (3):**
  - `tests\MdbReaderTests\MdbReaderTests.csproj` - Multi-targeted unit tests
  - `tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj` - Windows-specific x64 tests
  - `tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj` - Windows-specific x86 tests

**Current State:**
- MdbReader & JsonModel: net8.0;net7.0;net6.0;netstandard2.1
- MdbReaderTests: net8.0;net6.0
- MdbCreateJson: net8.0
- WindowsTests (x64/x86): net8.0-windows

**Target State:**
- MdbReader & JsonModel: net8.0;net7.0;net6.0;netstandard2.1;**net10.0** (add framework)
- MdbReaderTests: net8.0;net6.0;**net10.0** (add framework)
- MdbCreateJson: **net10.0** (replace framework)
- WindowsTests (x64/x86): **net10.0-windows** (replace framework)

### Selected Strategy

**All-At-Once Strategy** - All projects upgraded simultaneously in single coordinated operation.

**Rationale:**
- Small solution (6 projects, 7.2K LOC)
- Simple dependency structure (max depth 2, no circular dependencies)
- All projects marked as Low difficulty
- No security vulnerabilities
- Clear package update paths
- Multi-targeting approach minimizes risk (3 projects add net10.0 alongside existing frameworks)

### Discovered Metrics

| Metric | Value | Assessment |
|--------|-------|------------|
| Total Projects | 6 | Small solution |
| Dependency Depth | 2 | Shallow tree |
| Lines of Code | 7,221 | Small codebase |
| Risk Level | Low (all projects) | Minimal complexity |
| Security Vulnerabilities | 0 | No critical issues |
| Package Updates Required | 4 | Limited scope |
| API Issues | 52 (4 binary, 32 source, 1 behavioral) | Manageable |
| Multi-Targeting | 3 projects | Preserves backward compatibility |

### Complexity Classification

**Simple-to-Medium** solution with low execution risk:
- Projects are independently testable
- No blocking dependencies
- Package ecosystem mature and stable
- Multi-targeting reduces deployment risk

### Critical Issues

**API Compatibility:**
- **System.Linq.AsyncEnumerable** - Binary incompatible (4 occurrences in MdbReader/MdbReaderTests)
- **System.Data.OleDb APIs** - Source incompatible (30 occurrences in WindowsTests projects)
- **System.Text.Json.JsonSerializer.Deserialize** - Behavioral change (1 occurrence in MdbReaderTests)

**None are blocking**, but require attention during compilation and testing.

### Recommended Approach

Execute as single atomic upgrade operation:
1. Update all project files simultaneously (respecting multi-targeting strategy)
2. Update all package references in single pass
3. Build entire solution and address compilation errors
4. Run comprehensive test suite
5. Single commit for entire upgrade

### Iteration Strategy Used

**Fast Batch Approach** (2-3 detail iterations):
- Iteration 2.x: Foundation (dependency analysis, strategy, stubs)
- Iteration 3.1: Library projects details (MdbReader, JsonModel)
- Iteration 3.2: Application and test projects details (MdbCreateJson, MdbReaderTests, WindowsTests)
- Final: Success criteria and source control

## Migration Strategy

### Approach Selection

**Selected: All-At-Once Strategy**

All 6 projects will be upgraded simultaneously in a single atomic operation. All project files are updated to their target framework versions at once, creating a unified upgrade without intermediate states.

### Justification

**Why All-At-Once is appropriate:**

1. **Solution Size:** 6 projects with 7.2K LOC qualifies as small solution
2. **Low Complexity:** All projects rated Low difficulty in assessment
3. **Shallow Dependencies:** Maximum depth of 2 levels, no circular dependencies
4. **Clear Package Paths:** All 4 required package updates have clear target versions
5. **No Security Risks:** Zero security vulnerabilities to address
6. **Good Test Coverage:** 3 test projects covering core functionality
7. **Multi-Targeting Safety:** 3 projects add net10.0 alongside existing frameworks, reducing deployment risk

**Advantages for this solution:**
- ? Fastest completion time (single coordinated update)
- ? No multi-targeting complexity for intermediate states
- ? All projects benefit from .NET 10.0 simultaneously
- ? Clean dependency resolution (no mixed framework references)
- ? Single commit, single PR, single review cycle
- ? Simplified testing (validate entire solution at once)

**Risk Assessment:**
- ?? Low risk due to solution characteristics
- ?? Multi-targeting provides rollback path for libraries
- ?? Comprehensive test suite validates changes
- ?? No breaking API changes requiring extensive refactoring

### All-At-Once Strategy Rationale

**Atomic Operation Principles:**
- Update all `<TargetFramework>` or `<TargetFrameworks>` properties simultaneously
- Update all package references across all projects in single pass
- Restore dependencies once for entire solution
- Build entire solution to identify all compilation errors at once
- Fix all compilation errors in unified batch
- Run all tests to validate entire solution

**No Intermediate States:**
- Solution moves from "all .NET 6/7/8" to "all support .NET 10.0" in one operation
- No mixed-framework states to manage
- No incremental dependency resolution complexity

### Dependency-Based Ordering

While execution is atomic, understanding the dependency order helps structure validation:

**Logical Build Order:**
1. **MdbReader.csproj** (leaf dependency - foundation)
2. **JsonModel.csproj** (depends on MdbReader)
3. **All consuming projects** (applications and tests)

**In Practice (All-At-Once):**
- All projects updated simultaneously
- MSBuild resolves dependencies automatically
- Validation follows logical dependency order

### Multi-Targeting Strategy

**Projects Adding net10.0 (Append Strategy):**
- MdbReader.csproj: `<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1;net10.0</TargetFrameworks>`
- JsonModel.csproj: `<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1;net10.0</TargetFrameworks>`
- MdbReaderTests.csproj: `<TargetFrameworks>net8.0;net6.0;net10.0</TargetFrameworks>`

**Projects Replacing Framework:**
- MdbCreateJson.csproj: `<TargetFramework>net10.0</TargetFramework>`
- WindowsTests_x64.csproj: `<TargetFramework>net10.0-windows</TargetFramework>`
- WindowsTests_x86.csproj: `<TargetFramework>net10.0-windows</TargetFramework>`

**Conditional Package References:**
Multi-targeted projects may have conditional `<PackageReference>` elements with `Condition` attributes. These must be reviewed to ensure net10.0 is covered:
- If `Condition="'$(TargetFramework)' == 'net8.0'"` exists, consider if net10.0 needs similar reference
- If `Condition="'$(TargetFramework)' != 'netstandard2.1'"` exists, net10.0 will be included automatically

### Parallel vs Sequential Execution

**Execution Model:** Single coordinated batch operation
- All project file updates: Parallel (independent file modifications)
- Package updates: Parallel (independent PackageReference modifications)
- Restore: Single operation for entire solution
- Build: MSBuild parallelizes automatically based on dependencies
- Tests: Can be run in parallel (xUnit supports parallel execution)

### Phase Definitions (Logical, Not Task Boundaries)

**Phase 0: Prerequisites** (if applicable)
- Verify .NET 10.0 SDK installed
- Validate no global.json restrictions

**Phase 1: Atomic Upgrade**
- Update all project TargetFramework/TargetFrameworks properties
- Update all package references (4 packages across projects)
- Restore dependencies
- Build solution and fix all compilation errors
- **Success Criteria:** Solution builds with 0 errors

**Phase 2: Validation**
- Execute all test projects
- Address test failures
- **Success Criteria:** All tests pass

**Phase 3: Verification** (optional)
- Smoke test MdbCreateJson sample application
- Validate package functionality on net10.0
- **Success Criteria:** Expected functionality works correctly

## Detailed Dependency Analysis

### Dependency Graph Summary

The MdbReader solution has a clean, shallow dependency structure with a clear leaf-first migration path:

```
Level 0 (Leaf - No Dependencies):
??? MdbReader.csproj (5 dependants)

Level 1 (Depends on Level 0):
??? JsonModel.csproj ? MdbReader (2 dependants)

Level 2 (Top Level Applications/Tests):
??? MdbCreateJson.csproj ? JsonModel, MdbReader
??? MdbReaderTests.csproj ? JsonModel, MdbReader
??? WindowsTests_x64.csproj ? MdbReader
??? WindowsTests_x86.csproj ? MdbReader
```

**Dependency Characteristics:**
- **Maximum Depth:** 2 levels
- **Leaf Node:** MdbReader.csproj (core library)
- **Intermediate:** JsonModel.csproj (depends on MdbReader)
- **Top Level:** 4 consuming projects (applications and tests)
- **No Circular Dependencies:** Clean directed acyclic graph
- **Critical Path:** MdbReader ? JsonModel ? (MdbCreateJson | MdbReaderTests)

### Project Groupings by Migration Phase

For All-At-Once strategy, all projects are upgraded simultaneously, but logical grouping helps understand the architecture:

**Phase 1: Foundation Libraries**
- `src\MdbReader\MdbReader.csproj` - Core MDB reader library (leaf dependency)
- `src\JsonModel\JsonModel.csproj` - JSON serialization models

**Phase 2: Applications & Tests**
- `samples\MdbCreateJson\MdbCreateJson.csproj` - Sample CLI application
- `tests\MdbReaderTests\MdbReaderTests.csproj` - Cross-platform unit tests
- `tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj` - Windows x64 integration tests
- `tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj` - Windows x86 integration tests

### Multi-Targeting Considerations

Three projects use multi-targeting and will **add** net10.0 rather than replace:

| Project | Current Targets | New Targets | Strategy |
|---------|----------------|-------------|----------|
| MdbReader.csproj | net8.0;net7.0;net6.0;netstandard2.1 | net8.0;net7.0;net6.0;netstandard2.1;**net10.0** | Append |
| JsonModel.csproj | net8.0;net7.0;net6.0;netstandard2.1 | net8.0;net7.0;net6.0;netstandard2.1;**net10.0** | Append |
| MdbReaderTests.csproj | net8.0;net6.0 | net8.0;net6.0;**net10.0** | Append |

Three projects will **replace** their target framework:

| Project | Current Target | New Target | Strategy |
|---------|---------------|-----------|----------|
| MdbCreateJson.csproj | net8.0 | **net10.0** | Replace |
| WindowsTests_x64.csproj | net8.0-windows | **net10.0-windows** | Replace |
| WindowsTests_x86.csproj | net8.0-windows | **net10.0-windows** | Replace |

**Rationale for Multi-Targeting:**
- Maintains backward compatibility for library consumers
- Allows gradual adoption of .NET 10.0 in consuming applications
- Follows the assessment's proposed target frameworks exactly

### Critical Path Identification

**Build Order (though simultaneous update, this is the logical dependency order):**
1. MdbReader.csproj (no dependencies - must build first)
2. JsonModel.csproj (depends on MdbReader)
3. All top-level projects (depend on MdbReader and/or JsonModel)

**Testing Order:**
1. MdbReaderTests.csproj (validates core library)
2. WindowsTests_x64/x86.csproj (validates Windows-specific functionality)
3. MdbCreateJson.csproj smoke test (validates end-to-end JSON creation)

### Circular Dependency Analysis

**Result:** No circular dependencies detected. Clean dependency graph enables straightforward migration.

## Project-by-Project Plans

### Project: src\MdbReader\MdbReader.csproj

**Current State:** net8.0;net7.0;net6.0;netstandard2.1

**Target State:** net8.0;net7.0;net6.0;netstandard2.1;net10.0

**Project Info:**
- **Type:** ClassLibrary (SDK-style)
- **Dependencies:** 0 (leaf node)
- **Dependants:** 5 (JsonModel, MdbCreateJson, MdbReaderTests, WindowsTests_x64, WindowsTests_x86)
- **Files:** 59 code files
- **Lines of Code:** 6,214
- **Packages:** 6
- **Risk Level:** Low
- **Complexity:** Medium (largest codebase, binary incompatible APIs)

---

#### Migration Steps

**1. Prerequisites**
- Verify .NET 10.0 SDK installed
- No project-specific prerequisites

**2. Framework Update**
Update `<TargetFrameworks>` element in src\MdbReader\MdbReader.csproj:

```xml
<!-- OLD -->
<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1</TargetFrameworks>

<!-- NEW -->
<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1;net10.0</TargetFrameworks>
```

**3. Package Updates**

| Package | Current Version | Target Version | Reason |
|---------|----------------|----------------|---------|
| System.Collections.Immutable | 8.0.0 | 10.0.2 | .NET 10.0 compatibility |
| System.Text.Encoding.CodePages | 8.0.0 | 10.0.2 | .NET 10.0 compatibility |
| MMKiwi.Collections | 0.2.* | 0.2.* | ? Compatible (no change) |
| NetEscapades.EnumGenerators | 1.0.0-beta07 | 1.0.0-beta07 | ? Compatible (no change) |
| PolySharp | 1.14.1 | 1.14.1 | ? Compatible (no change) |
| System.Linq.Async | 6.0.* | 6.0.* | ? Compatible (no change) |

**Update PackageReferences:**

```xml
<PackageReference Include="System.Collections.Immutable" Version="10.0.2" />
<PackageReference Include="System.Text.Encoding.CodePages" Version="10.0.2" />
```

**4. Expected Breaking Changes**

**Binary Incompatible APIs (3 occurrences):**
- **System.Linq.AsyncEnumerable** - Used for async LINQ operations
  - **Mitigation:** System.Linq.Async package (6.0.*) handles compatibility
  - **Expected Impact:** No code changes needed; package provides compatible implementation
  - **Files Affected:** Assessment indicates 3 occurrences in MdbReader project
  - **Validation:** Build project for net10.0 and verify async enumeration works

**Potential Issues:**
- Conditional compilation directives (`#if NET8_0`) may need net10.0 variants (`#if NET8_0_OR_GREATER`)
- Ensure no framework-specific workarounds in code that assume net8.0 is the latest

**5. Code Modifications**

**Expected Changes:**
- **None anticipated** - System.Linq.Async package should handle AsyncEnumerable compatibility
- **If compilation errors occur:**
  - Review uses of `AsyncEnumerable.Empty()`, `AsAsyncEnumerable()`, async LINQ methods
  - Verify `using System.Linq;` includes System.Linq.Async namespace
  - Check for explicit type references to `System.Linq.AsyncEnumerable`

**Areas Requiring Review:**
- Async enumeration patterns (await foreach, ToAsyncEnumerable)
- LINQ operations on IAsyncEnumerable<T>
- Custom async iterators (async methods returning IAsyncEnumerable<T>)

**6. Testing Strategy**

**Unit Tests:** Covered by MdbReaderTests.csproj (will be upgraded and run)

**Validation Steps:**
1. Build project for net10.0 target: `dotnet build src\MdbReader\MdbReader.csproj -f net10.0`
2. Verify no compilation errors
3. Verify no build warnings related to API usage
4. Check that async enumeration code compiles and type-checks correctly
5. Validate via MdbReaderTests.csproj test execution (net10.0 target)

**7. Validation Checklist**
- [ ] Project builds successfully for net10.0
- [ ] Project builds successfully for all other target frameworks (net8.0, net7.0, net6.0, netstandard2.1)
- [ ] No compilation errors
- [ ] No new build warnings
- [ ] Package restore succeeds
- [ ] No dependency conflicts
- [ ] Async enumeration code compiles without errors
- [ ] MdbReaderTests pass for net10.0 target

---

### Project: src\JsonModel\JsonModel.csproj

**Current State:** net8.0;net7.0;net6.0;netstandard2.1

**Target State:** net8.0;net7.0;net6.0;netstandard2.1;net10.0

**Project Info:**
- **Type:** ClassLibrary (SDK-style)
- **Dependencies:** 1 (MdbReader)
- **Dependants:** 2 (MdbCreateJson, MdbReaderTests)
- **Files:** 4 code files
- **Lines of Code:** 94
- **Packages:** 2
- **Risk Level:** Low
- **Complexity:** Low (small, simple JSON models)

---

#### Migration Steps

**1. Prerequisites**
- MdbReader.csproj upgraded (dependency)

**2. Framework Update**
Update `<TargetFrameworks>` element in src\JsonModel\JsonModel.csproj:

```xml
<!-- OLD -->
<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1</TargetFrameworks>

<!-- NEW -->
<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1;net10.0</TargetFrameworks>
```

**3. Package Updates**

| Package | Current Version | Target Version | Reason |
|---------|----------------|----------------|---------|
| System.Text.Json | 8.0.3 | 10.0.2 | .NET 10.0 compatibility |
| PolySharp | 1.14.1 | 1.14.1 | ? Compatible (no change) |

**Update PackageReferences:**

```xml
<PackageReference Include="System.Text.Json" Version="10.0.2" />
```

**4. Expected Breaking Changes**

**No Breaking Changes Expected:**
- Simple JSON model classes using System.Text.Json attributes
- No reported API compatibility issues in assessment
- System.Text.Json 10.0.2 is backward compatible for standard usage patterns

**Potential Areas of Interest:**
- New JSON serialization features in .NET 10.0 (not breaking, but available)
- Performance improvements in System.Text.Json

**5. Code Modifications**

**Expected Changes:** None

**Areas Requiring Review:**
- JSON attribute usage ([JsonPropertyName], [JsonIgnore], etc.)
- Custom converters (if any)
- Serialization/deserialization behavior (validated via tests)

**6. Testing Strategy**

**Unit Tests:** Covered by MdbReaderTests.csproj (will validate JSON model behavior)

**Validation Steps:**
1. Build project for net10.0 target: `dotnet build src\JsonModel\JsonModel.csproj -f net10.0`
2. Verify no compilation errors or warnings
3. Validate JSON serialization via MdbReaderTests (especially tests using JsonModel classes)

**7. Validation Checklist**
- [ ] Project builds successfully for net10.0
- [ ] Project builds successfully for all other target frameworks
- [ ] No compilation errors or warnings
- [ ] Package restore succeeds
- [ ] No dependency conflicts with updated MdbReader reference
- [ ] JSON model classes serialize/deserialize correctly (validated via tests)

---

### Project: samples\MdbCreateJson\MdbCreateJson.csproj

**Current State:** net8.0

**Target State:** net10.0

**Project Info:**
- **Type:** DotNetCoreApp (SDK-style) - CLI application
- **Dependencies:** 2 (JsonModel, MdbReader)
- **Dependants:** 0
- **Files:** 1 code file
- **Lines of Code:** 102
- **Packages:** 0 (references project dependencies only)
- **Risk Level:** Low
- **Complexity:** Low (small sample application)

---

#### Migration Steps

**1. Prerequisites**
- MdbReader.csproj upgraded (dependency)
- JsonModel.csproj upgraded (dependency)

**2. Framework Update**
Update `<TargetFramework>` element in samples\MdbCreateJson\MdbCreateJson.csproj:

```xml
<!-- OLD -->
<TargetFramework>net8.0</TargetFramework>

<!-- NEW -->
<TargetFramework>net10.0</TargetFramework>
```

**Note:** This is a **replacement** (singular TargetFramework), not multi-targeting.

**3. Package Updates**

**No Direct Package Updates:** This project only references other projects (MdbReader and JsonModel).

**Transitive Dependencies:** Will automatically use net10.0 versions of:
- System.Collections.Immutable 10.0.2 (via MdbReader)
- System.Text.Encoding.CodePages 10.0.2 (via MdbReader)
- System.Text.Json 10.0.2 (via JsonModel)

**4. Expected Breaking Changes**

**No Breaking Changes Expected:**
- Simple CLI application
- No reported API compatibility issues in assessment
- Dependencies (MdbReader, JsonModel) handle any framework-specific concerns

**5. Code Modifications**

**Expected Changes:** None

**Areas Requiring Review:**
- Command-line argument parsing
- File I/O operations
- JSON serialization calls (using JsonModel)
- MDB reading operations (using MdbReader)

**6. Testing Strategy**

**No Automated Tests:** This is a sample application

**Manual Validation:**
1. Build application: `dotnet build samples\MdbCreateJson\MdbCreateJson.csproj`
2. Run application with test MDB file: `dotnet run --project samples\MdbCreateJson\MdbCreateJson.csproj -- <test.mdb>`
3. Verify JSON output is generated correctly
4. Compare output with known-good JSON from net8.0 version

**7. Validation Checklist**
- [ ] Project builds successfully for net10.0
- [ ] No compilation errors or warnings
- [ ] Application runs without exceptions
- [ ] JSON output is generated
- [ ] Output format matches expectations
- [ ] Sample MDB files are processed correctly

---

### Project: tests\MdbReaderTests\MdbReaderTests.csproj

**Current State:** net8.0;net6.0

**Target State:** net8.0;net6.0;net10.0

**Project Info:**
- **Type:** DotNetCoreApp (SDK-style) - xUnit test project
- **Dependencies:** 2 (JsonModel, MdbReader)
- **Dependants:** 0
- **Files:** 7 code files
- **Lines of Code:** 501
- **Packages:** 10
- **Risk Level:** Low
- **Complexity:** Medium (API compatibility issues, multi-targeting)

---

#### Migration Steps

**1. Prerequisites**
- MdbReader.csproj upgraded (dependency)
- JsonModel.csproj upgraded (dependency)

**2. Framework Update**
Update `<TargetFrameworks>` element in tests\MdbReaderTests\MdbReaderTests.csproj:

```xml
<!-- OLD -->
<TargetFrameworks>net8.0;net6.0</TargetFrameworks>

<!-- NEW -->
<TargetFrameworks>net8.0;net6.0;net10.0</TargetFrameworks>
```

**3. Package Updates**

| Package | Current Version | Target Version | Reason |
|---------|----------------|----------------|---------|
| Microsoft.NET.Test.Sdk | 17.10.0 | 17.10.0 | ? Compatible |
| xunit | 2.8.1 | 2.8.1 | ? Compatible |
| xunit.runner.visualstudio | 2.8.1 | 2.8.1 | ? Compatible |
| xunit.runner.utility | 2.8.1 | 2.8.1 | ? Compatible |
| FluentAssertions | 6.12.0 | 6.12.0 | ? Compatible |
| System.Linq.Async | 6.0.* | 6.0.* | ? Compatible |
| System.Threading.Tasks.Parallel | 4.3.* | (Remove) | ?? Included with framework |
| PolySharp | 1.14.1 | 1.14.1 | ? Compatible |
| Microsoft.CodeAnalysis.CSharp.Workspaces | 4.10.0 | 4.10.0 | ? Compatible |
| Microsoft.CodeAnalysis.NetAnalyzers | 8.0.0 | 8.0.0 | ? Compatible |

**Package Recommendation:**
- **System.Threading.Tasks.Parallel** (4.3.*): This functionality is included in .NET 10.0 framework. Consider removing this package reference as it's redundant.

**4. Expected Breaking Changes**

**Binary Incompatible APIs (1 occurrence):**
- **System.Linq.AsyncEnumerable** - Used in tests for async LINQ
  - **Mitigation:** System.Linq.Async package (6.0.*) provides compatibility
  - **Expected Impact:** No code changes needed

**Source Incompatible APIs (2 occurrences):**
- **System.TimeSpan.FromSeconds(Double)** - Method signature changed or overload added
  - **Impact:** Recompilation should resolve; no code changes expected
  - **Validation:** Compile and run tests

**Behavioral Change (1 occurrence):**
- **System.Text.Json.JsonSerializer.Deserialize** - Deserialization behavior may differ
  - **Impact:** Test assertions may need adjustment if behavior intentionally changed
  - **Validation:** Run tests and review failures for JSON deserialization tests
  - **Mitigation:** Review .NET 10.0 System.Text.Json release notes if tests fail

**5. Code Modifications**

**Expected Changes:** Minimal to none

**If Compilation Errors Occur:**
- AsyncEnumerable usage: Verify System.Linq.Async package handles compatibility
- TimeSpan.FromSeconds: Check if ambiguous overload resolution occurs (add explicit cast if needed)

**If Tests Fail:**
- JSON deserialization tests: Review expected vs actual behavior
- Check .NET 10.0 breaking changes documentation for System.Text.Json
- Update test assertions if behavior change is intentional
- Fix code if tests reveal actual bugs

**6. Testing Strategy**

**Automated Tests:** This project IS the test suite for MdbReader and JsonModel

**Validation Steps:**
1. Build for net10.0: `dotnet build tests\MdbReaderTests\MdbReaderTests.csproj -f net10.0`
2. Run tests for net10.0: `dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net10.0`
3. Verify all tests pass
4. Run tests for all target frameworks to ensure no regressions

**Expected Test Results:**
- All tests should pass on net10.0
- If failures occur, investigate JSON serialization behavior first
- Compare results across net8.0, net6.0, and net10.0 to identify differences

**7. Validation Checklist**
- [ ] Project builds successfully for net10.0
- [ ] Project builds successfully for net8.0 and net6.0
- [ ] No compilation errors
- [ ] No new build warnings
- [ ] All tests pass on net10.0
- [ ] All tests pass on net8.0 and net6.0 (no regressions)
- [ ] Test execution time is reasonable
- [ ] No unexpected test skips

---

### Project: tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj

**Current State:** net8.0-windows

**Target State:** net10.0-windows

**Project Info:**
- **Type:** DotNetCoreApp (SDK-style) - xUnit test project, Windows-specific, x64 architecture
- **Dependencies:** 1 (MdbReader)
- **Dependants:** 0
- **Files:** 5 code files
- **Lines of Code:** 155
- **Packages:** 9
- **Risk Level:** Low
- **Complexity:** Medium (OleDb API compatibility, Windows-specific, architecture-specific)

---

#### Migration Steps

**1. Prerequisites**
- MdbReader.csproj upgraded (dependency)
- Windows environment with x64 architecture
- Microsoft Access Database Engine (ACE) installed (for OleDb driver)

**2. Framework Update**
Update `<TargetFramework>` element in tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj:

```xml
<!-- OLD -->
<TargetFramework>net8.0-windows</TargetFramework>

<!-- NEW -->
<TargetFramework>net10.0-windows</TargetFramework>
```

**Note:** This is a **replacement** for Windows-specific application.

**3. Package Updates**

| Package | Current Version | Target Version | Reason |
|---------|----------------|----------------|---------|
| System.Data.OleDb | 8.0.0 | 10.0.2 | .NET 10.0 compatibility |
| Microsoft.NET.Test.Sdk | 17.10.0 | 17.10.0 | ? Compatible |
| xunit | 2.8.1 | 2.8.1 | ? Compatible |
| xunit.runner.visualstudio | 2.8.1 | 2.8.1 | ? Compatible |
| xunit.runner.utility | 2.8.1 | 2.8.1 | ? Compatible |
| FluentAssertions | 6.12.0 | 6.12.0 | ? Compatible |
| System.Linq.Async | 6.0.* | 6.0.* | ? Compatible |
| System.Threading.Tasks.Parallel | 4.3.* | (Remove) | ?? Included with framework |
| PolySharp | 1.14.1 | 1.14.1 | ? Compatible |
| Microsoft.CodeAnalysis.CSharp.Workspaces | 4.10.0 | 4.10.0 | ? Compatible |
| Microsoft.CodeAnalysis.NetAnalyzers | 8.0.0 | 8.0.0 | ? Compatible |

**Update PackageReferences:**

```xml
<PackageReference Include="System.Data.OleDb" Version="10.0.2" />
```

**Package Recommendation:**
- **System.Threading.Tasks.Parallel**: Remove as redundant with .NET 10.0 framework

**4. Expected Breaking Changes**

**Source Incompatible APIs (15 occurrences):**

All are **System.Data.OleDb** APIs:
- **OleDbDataReader.Item[String]** (8 occurrences) - Indexer property
- **OleDbDataReader.GetOrdinal(String)** (2 occurrences)
- **OleDbDataReader.GetValues(Object[])** (2 occurrences)
- **OleDbDataReader.FieldCount** (2 occurrences)
- **OleDbDataReader.Read()** (2 occurrences)
- **OleDbCommand.ExecuteReader()** (2 occurrences)
- **OleDbCommand constructor** (2 occurrences)
- **OleDbConnection.Open()** (2 occurrences)
- **OleDbConnection constructor** (2 occurrences)

**Impact:** Source incompatible means recompilation required, but likely no code changes
**Mitigation:** Update System.Data.OleDb package to 10.0.2, recompile

**5. Code Modifications**

**Expected Changes:** None (package update should resolve compatibility)

**If Compilation Errors Occur:**
- Review OleDb API usages for signature changes
- Check for new overloads causing ambiguity
- Verify OleDbConnection connection string format is compatible
- Ensure OleDbDataReader usage patterns are supported

**Areas Requiring Review:**
- OleDb connection string construction
- Data reader column access patterns
- Command execution and parameter binding
- Resource disposal (using statements, IDisposable)

**6. Testing Strategy**

**Automated Tests:** xUnit tests validating MdbReader against OleDb as reference

**Prerequisites for Test Execution:**
- Windows x64 environment
- Microsoft Access Database Engine (ACE) x64 driver installed
- Test MDB files available

**Validation Steps:**
1. Build for net10.0-windows: `dotnet build tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj`
2. Run tests: `dotnet test tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj`
3. Verify all tests pass
4. Compare MdbReader output with OleDb output (test validates equivalence)

**Expected Test Results:**
- All tests should pass
- OleDb driver should work correctly with System.Data.OleDb 10.0.2
- MdbReader and OleDb results should match (as validated by tests)

**7. Validation Checklist**
- [ ] Project builds successfully for net10.0-windows
- [ ] No compilation errors
- [ ] No new build warnings related to OleDb APIs
- [ ] System.Data.OleDb 10.0.2 package restores successfully
- [ ] All tests pass on Windows x64 environment
- [ ] OleDb driver loads correctly
- [ ] MDB files are read correctly via OleDb
- [ ] MdbReader and OleDb results match

---

### Project: tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj

**Current State:** net8.0-windows

**Target State:** net10.0-windows

**Project Info:**
- **Type:** DotNetCoreApp (SDK-style) - xUnit test project, Windows-specific, x86 architecture
- **Dependencies:** 1 (MdbReader)
- **Dependants:** 0
- **Files:** 5 code files
- **Lines of Code:** 155
- **Packages:** 9
- **Risk Level:** Low
- **Complexity:** Medium (OleDb API compatibility, Windows-specific, architecture-specific)

---

#### Migration Steps

**Identical to WindowsTests_x64.csproj with x86 architecture requirement**

**1. Prerequisites**
- MdbReader.csproj upgraded (dependency)
- Windows environment with x86 support
- Microsoft Access Database Engine (ACE) x86 installed (for OleDb driver)

**2. Framework Update**
Update `<TargetFramework>` element in tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj:

```xml
<!-- OLD -->
<TargetFramework>net8.0-windows</TargetFramework>

<!-- NEW -->
<TargetFramework>net10.0-windows</TargetFramework>
```

**3. Package Updates**

Same as WindowsTests_x64.csproj:
- **System.Data.OleDb:** 8.0.0 ? 10.0.2
- All other packages compatible (no updates needed)
- Remove System.Threading.Tasks.Parallel (redundant)

**4. Expected Breaking Changes**

Same 15 source incompatible System.Data.OleDb API occurrences as x64 version.

**5. Code Modifications**

Expected: None (identical codebase to x64 version, package update resolves compatibility)

**6. Testing Strategy**

**Prerequisites for Test Execution:**
- Windows environment with x86 support
- Microsoft Access Database Engine (ACE) x86 driver installed
- Test MDB files available

**Validation Steps:**
1. Build for net10.0-windows: `dotnet build tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj`
2. Run tests with x86 runtime: `dotnet test tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj`
3. Verify all tests pass
4. Confirm x86 architecture is used (check process architecture in test output if available)

**7. Validation Checklist**
- [ ] Project builds successfully for net10.0-windows
- [ ] No compilation errors
- [ ] No new build warnings related to OleDb APIs
- [ ] System.Data.OleDb 10.0.2 package restores successfully
- [ ] All tests pass on Windows x86 environment
- [ ] OleDb driver (x86) loads correctly
- [ ] MDB files are read correctly via OleDb (x86)
- [ ] MdbReader and OleDb results match

## Package Update Reference

### Overview

The MdbReader solution requires **4 package updates** to support .NET 10.0. All packages have clear upgrade paths with known compatible versions.

### Consolidated Package Update Matrix

| Package | Current Version | Target Version | Projects Affected | Update Reason | Priority |
|---------|----------------|----------------|-------------------|---------------|----------|
| **System.Collections.Immutable** | 8.0.0 | 10.0.2 | MdbReader.csproj (1) | .NET 10.0 compatibility | High |
| **System.Data.OleDb** | 8.0.0 | 10.0.2 | WindowsTests_x64.csproj, WindowsTests_x86.csproj (2) | .NET 10.0 compatibility, resolves 30 source incompatible APIs | High |
| **System.Text.Encoding.CodePages** | 8.0.0 | 10.0.2 | MdbReader.csproj (1) | .NET 10.0 compatibility | High |
| **System.Text.Json** | 8.0.3 | 10.0.2 | JsonModel.csproj (1) | .NET 10.0 compatibility | High |

**Total Package Updates:** 4 packages across 4 projects (5 PackageReference updates total)

### Compatible Packages (No Update Required)

These packages are already compatible with .NET 10.0 and require no version changes:

| Package | Version | Projects Affected | Notes |
|---------|---------|-------------------|-------|
| Microsoft.NET.Test.Sdk | 17.10.0 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Test infrastructure |
| xunit | 2.8.1 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Test framework |
| xunit.runner.visualstudio | 2.8.1 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Test runner |
| xunit.runner.utility | 2.8.1 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Test utilities |
| FluentAssertions | 6.12.0 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Test assertions |
| System.Linq.Async | 6.0.* | MdbReader, MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (4) | Async LINQ support |
| PolySharp | 1.14.1 | JsonModel, MdbReader, MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (5) | Polyfill library |
| MMKiwi.Collections | 0.2.* | MdbReader.csproj (1) | Custom collections |
| NetEscapades.EnumGenerators | 1.0.0-beta07 | MdbReader.csproj (1) | Code generator |
| Microsoft.CodeAnalysis.CSharp.Workspaces | 4.10.0 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Roslyn workspaces |
| Microsoft.CodeAnalysis.NetAnalyzers | 8.0.0 | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Code analyzers |

### Packages to Remove (Redundant with Framework)

| Package | Current Version | Projects Affected | Reason |
|---------|----------------|-------------------|--------|
| System.Threading.Tasks.Parallel | 4.3.* | MdbReaderTests, WindowsTests_x64, WindowsTests_x86 (3) | Functionality included in .NET 10.0 framework |

**Recommendation:** Remove these PackageReferences during upgrade to reduce dependency bloat.

### Project-Specific Package Update Details

#### MdbReader.csproj

**Packages to Update:**
```xml
<PackageReference Include="System.Collections.Immutable" Version="10.0.2" />
<PackageReference Include="System.Text.Encoding.CodePages" Version="10.0.2" />
```

**Compatible Packages (no change):**
- MMKiwi.Collections 0.2.*
- NetEscapades.EnumGenerators 1.0.0-beta07
- PolySharp 1.14.1
- System.Linq.Async 6.0.*

---

#### JsonModel.csproj

**Packages to Update:**
```xml
<PackageReference Include="System.Text.Json" Version="10.0.2" />
```

**Compatible Packages (no change):**
- PolySharp 1.14.1

---

#### MdbReaderTests.csproj

**No Packages to Update:** All packages already compatible

**Packages to Consider Removing:**
```xml
<!-- Remove - redundant with framework -->
<PackageReference Include="System.Threading.Tasks.Parallel" Version="4.3.*" />
```

---

#### WindowsTests_x64.csproj & WindowsTests_x86.csproj

**Packages to Update:**
```xml
<PackageReference Include="System.Data.OleDb" Version="10.0.2" />
```

**Packages to Consider Removing:**
```xml
<!-- Remove - redundant with framework -->
<PackageReference Include="System.Threading.Tasks.Parallel" Version="4.3.*" />
```

**Compatible Packages (no change):**
- Microsoft.NET.Test.Sdk 17.10.0
- xunit 2.8.1
- xunit.runner.visualstudio 2.8.1
- xunit.runner.utility 2.8.1
- FluentAssertions 6.12.0
- System.Linq.Async 6.0.*
- PolySharp 1.14.1
- Microsoft.CodeAnalysis.CSharp.Workspaces 4.10.0
- Microsoft.CodeAnalysis.NetAnalyzers 8.0.0

### Package Update Execution Order

For All-At-Once strategy, all package updates happen simultaneously. However, logical grouping:

**Group 1: Core Library Packages** (parallel)
- System.Collections.Immutable ? 10.0.2 (MdbReader)
- System.Text.Encoding.CodePages ? 10.0.2 (MdbReader)
- System.Text.Json ? 10.0.2 (JsonModel)

**Group 2: Test Project Packages** (parallel)
- System.Data.OleDb ? 10.0.2 (WindowsTests_x64, WindowsTests_x86)

**Group 3: Cleanup** (optional, parallel)
- Remove System.Threading.Tasks.Parallel from 3 test projects

### Transitive Dependencies

**No Known Conflicts:** Assessment indicates clean package graph. Transitive dependencies will automatically resolve to .NET 10.0-compatible versions.

**Verification After Update:**
```bash
dotnet list package --include-transitive
dotnet list package --vulnerable
```

### Package Update Risks

| Package | Risk Level | Justification |
|---------|------------|---------------|
| System.Collections.Immutable | ?? Low | Standard framework library, stable API |
| System.Data.OleDb | ?? Medium | 30 source incompatible APIs, but recompilation expected to resolve |
| System.Text.Encoding.CodePages | ?? Low | Stable encoding library, no breaking changes expected |
| System.Text.Json | ?? Medium | 1 behavioral change noted, existing tests will validate |

**Overall Package Update Risk:** ?? Low to Medium

## Breaking Changes Catalog

### Overview

The assessment identified **52 API compatibility issues** across the solution:
- **4 Binary Incompatible** - Require code changes or package updates
- **32 Source Incompatible** - Require recompilation, likely no code changes
- **1 Behavioral Change** - Runtime behavior difference, validation needed
- **11,337 Compatible** - No issues

### Binary Incompatible APIs (High Priority)

#### 1. System.Linq.AsyncEnumerable (4 occurrences)

**Type:** T:System.Linq.AsyncEnumerable

**Affected Projects:**
- MdbReader.csproj (3 occurrences)
- MdbReaderTests.csproj (1 occurrence)

**Issue Description:**
Binary incompatibility with AsyncEnumerable type from System.Linq namespace. This type is used for async LINQ operations over IAsyncEnumerable<T> sequences.

**Root Cause:**
The System.Linq.AsyncEnumerable type may have changed assembly location or signature between .NET 8.0 and .NET 10.0.

**Migration Path:**
? **System.Linq.Async NuGet Package (6.0.*)** provides compatibility layer
- Both projects already reference System.Linq.Async 6.0.*
- Package provides AsyncEnumerable implementation compatible with .NET 10.0
- No code changes expected

**Action Required:**
1. Verify System.Linq.Async package is referenced (already present)
2. Build for net10.0 and check for compilation errors
3. If errors occur, add explicit `using System.Linq;` directive
4. Validate async enumeration code compiles and runs correctly

**Expected Outcome:** No code changes needed; package handles compatibility

**Code Example (if changes needed):**
```csharp
// Ensure using directive present
using System.Linq; // Brings in AsyncEnumerable from System.Linq.Async package

// Typical usage patterns (should work unchanged)
IAsyncEnumerable<T> sequence = AsyncEnumerable.Empty<T>();
await foreach (var item in sequence) { /* ... */ }
var result = await sequence.ToListAsync();
```

**Risk Level:** ?? Medium (mitigated by existing package reference)

---

### Source Incompatible APIs (Medium Priority)

#### 2. System.Data.OleDb APIs (30 occurrences)

**Affected Projects:**
- WindowsTests_x64.csproj (15 occurrences)
- WindowsTests_x86.csproj (15 occurrences)

**API Details:**

| API | Occurrences | Category | Impact |
|-----|-------------|----------|---------|
| P:System.Data.OleDb.OleDbDataReader.Item(System.String) | 8 | Property Indexer | Recompilation |
| M:System.Data.OleDb.OleDbDataReader.GetOrdinal(System.String) | 2 | Method | Recompilation |
| M:System.Data.OleDb.OleDbDataReader.GetValues(System.Object[]) | 2 | Method | Recompilation |
| P:System.Data.OleDb.OleDbDataReader.FieldCount | 2 | Property | Recompilation |
| M:System.Data.OleDb.OleDbDataReader.Read | 2 | Method | Recompilation |
| T:System.Data.OleDb.OleDbDataReader | 2 | Type | Recompilation |
| M:System.Data.OleDb.OleDbCommand.ExecuteReader | 2 | Method | Recompilation |
| T:System.Data.OleDb.OleDbCommand | 2 | Type | Recompilation |
| M:System.Data.OleDb.OleDbCommand.#ctor(System.String,System.Data.OleDb.OleDbConnection) | 2 | Constructor | Recompilation |
| M:System.Data.OleDb.OleDbConnection.Open | 2 | Method | Recompilation |
| T:System.Data.OleDb.OleDbConnection | 2 | Type | Recompilation |
| M:System.Data.OleDb.OleDbConnection.#ctor(System.String) | 2 | Constructor | Recompilation |

**Issue Description:**
Source incompatibility means API signatures or metadata changed in a way that requires recompilation, but existing source code should compile without changes.

**Root Cause:**
System.Data.OleDb package updated from 8.0.0 to 10.0.2, bringing .NET 10.0 metadata.

**Migration Path:**
? **Update System.Data.OleDb package to 10.0.2**
- Recompile projects with new package version
- No code changes expected (source compatible after recompilation)

**Action Required:**
1. Update System.Data.OleDb PackageReference to 10.0.2
2. Rebuild WindowsTests projects
3. Run tests to validate OleDb functionality
4. If compilation errors occur, review API usages (unlikely)

**Expected Outcome:** Clean build after package update and recompilation

**Typical Usage Patterns (should work unchanged):**
```csharp
using (var connection = new OleDbConnection(connectionString))
{
    connection.Open();
    using (var command = new OleDbCommand(sql, connection))
    {
        using (var reader = command.ExecuteReader())
        {
            while (reader.Read())
            {
                int fieldCount = reader.FieldCount;
                int ordinal = reader.GetOrdinal("ColumnName");
                object value = reader["ColumnName"];
                object[] values = new object[fieldCount];
                reader.GetValues(values);
            }
        }
    }
}
```

**Risk Level:** ?? Low (package update resolves, test projects only)

---

#### 3. System.TimeSpan.FromSeconds (2 occurrences)

**API:** M:System.TimeSpan.FromSeconds(System.Double)

**Affected Projects:**
- MdbReaderTests.csproj (2 occurrences)

**Issue Description:**
Source incompatibility in TimeSpan.FromSeconds method, possibly due to new overloads or metadata changes.

**Migration Path:**
Recompilation should resolve. If ambiguous overload resolution occurs, add explicit cast.

**Action Required:**
1. Build project for net10.0
2. If compilation error occurs, check error message
3. Add explicit cast if needed: `TimeSpan.FromSeconds((double)value)`

**Expected Outcome:** Likely no action needed; recompilation resolves

**Risk Level:** ?? Low

---

### Behavioral Changes (Low Priority)

#### 4. System.Text.Json.JsonSerializer.Deserialize (1 occurrence)

**API:** M:System.Text.Json.JsonSerializer.Deserialize(System.IO.Stream,System.Type,System.Text.Json.JsonSerializerOptions)

**Affected Projects:**
- MdbReaderTests.csproj (1 occurrence)

**Issue Description:**
Behavioral change in JSON deserialization. The method signature is compatible, but runtime behavior may differ (e.g., handling of edge cases, default options, error messages).

**Migration Path:**
? **Validation via existing tests**
- Run MdbReaderTests for net10.0
- Review any test failures related to JSON deserialization
- Check .NET 10.0 System.Text.Json release notes for intentional behavior changes

**Potential Behavioral Differences:**
- JSON property name matching (case sensitivity, naming policies)
- Handling of unknown properties
- Number parsing (handling of large numbers, precision)
- Date/time serialization formats
- Error messages or exception types

**Action Required:**
1. Update System.Text.Json package to 10.0.2 (JsonModel.csproj)
2. Run MdbReaderTests for net10.0
3. If tests fail:
   - Review test assertions for hard-coded expectations
   - Check if behavior change is documented in .NET 10.0 release notes
   - Update test expectations if new behavior is correct
   - Fix code if tests reveal actual bugs

**Expected Outcome:** Tests likely pass; if not, investigate specific failures

**Code Example (typical usage):**
```csharp
using System.Text.Json;

// Deserialize from stream
var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };
var result = JsonSerializer.Deserialize(stream, typeof(MyType), options);
```

**Risk Level:** ?? Low (existing tests will catch issues)

---

### Framework Breaking Changes

#### .NET 10.0 General Breaking Changes

**Reference:** https://learn.microsoft.com/en-us/dotnet/core/compatibility/10.0

**Areas to Monitor:**
- **Core Libraries:** API changes in System.* namespaces
- **ASP.NET Core:** Not applicable (no web projects)
- **Runtime:** Performance characteristics, GC behavior
- **Serialization:** System.Text.Json behavior (covered above)

**Assessment-Specific Findings:**
- No additional framework-level breaking changes identified in assessment beyond the 52 APIs cataloged above

---

### Conditional Compilation Considerations

**Multi-Targeting Projects:** MdbReader, JsonModel, MdbReaderTests

**Potential Issues:**
- Conditional compilation directives (`#if NET8_0`) that assume net8.0 is the latest
- Framework-specific workarounds that may not be needed on net10.0

**Recommended Review:**
Search for these patterns:
```csharp
#if NET8_0
// Workaround for net8.0
#endif

#if !NET6_0 && !NET7_0
// Applies to net8.0, but what about net10.0?
#endif
```

**Recommended Patterns:**
```csharp
#if NET8_0_OR_GREATER
// Applies to net8.0, net9.0, net10.0, etc.
#endif

#if NET10_0
// Specific to net10.0
#endif
```

**Action:** Review code for conditional compilation during build phase

---

### Summary of Actions by Category

**High Priority (Before Build):**
- ? Update 4 NuGet packages (System.Collections.Immutable, System.Data.OleDb, System.Text.Encoding.CodePages, System.Text.Json)
- ? Verify System.Linq.Async package reference present

**Medium Priority (During Build):**
- ? Recompile all projects for net10.0
- ? Address any compilation errors (unlikely based on analysis)
- ? Review conditional compilation directives

**Low Priority (During Testing):**
- ? Run all tests, especially JSON deserialization tests
- ? Validate OleDb functionality in Windows tests
- ? Confirm async enumeration patterns work correctly

**Risk Summary:**
- ?? **Overall Risk: LOW** - Most issues resolved by package updates and recompilation
- ?? **Moderate Attention Required:** AsyncEnumerable binary incompatibility (mitigated by existing package), OleDb source incompatibility (resolved by package update)
- ?? **Low Concern:** Behavioral change in JSON deserialization (validated by tests)

## Testing & Validation Strategy

### Multi-Level Testing Approach

The MdbReader solution has comprehensive test coverage across 3 test projects. Validation follows a layered approach from unit tests to integration tests to manual smoke tests.

---

### Level 1: Per-Project Build Validation

**Executed during atomic upgrade operation**

#### For Each Project

**Validation Steps:**
1. **Package Restore:** `dotnet restore <project>.csproj`
   - Verify no restore errors
   - Check for package conflict warnings
   
2. **Build for net10.0:** `dotnet build <project>.csproj -f net10.0` (or appropriate target)
   - Verify 0 compilation errors
   - Review and address any warnings
   
3. **Multi-Target Build Validation** (for MdbReader, JsonModel, MdbReaderTests):
   - Build all target frameworks: `dotnet build <project>.csproj`
   - Verify net10.0, net8.0, net7.0, net6.0 (and netstandard2.1) all build successfully
   - Confirm no cross-framework issues

**Success Criteria:**
- ? Package restore completes without errors
- ? Project builds for net10.0 with 0 errors
- ? Multi-targeted projects build for all frameworks
- ? No new warnings introduced (or warnings understood and documented)

---

### Level 2: Unit & Integration Testing

**Executed after all projects build successfully**

#### Test Project: MdbReaderTests.csproj

**Purpose:** Validates core MdbReader and JsonModel functionality

**Test Execution:**
```bash
# Run tests for net10.0
dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net10.0 --logger "console;verbosity=detailed"

# Run tests for all target frameworks
dotnet test tests\MdbReaderTests\MdbReaderTests.csproj --logger "console;verbosity=detailed"
```

**Focus Areas:**
- MDB file parsing and reading
- JSON model serialization/deserialization (validates System.Text.Json behavioral change)
- Async enumeration patterns (validates AsyncEnumerable compatibility)
- Cross-platform functionality

**Expected Results:**
- All tests pass on net10.0
- All tests pass on net8.0 and net6.0 (no regressions)
- No test execution errors or crashes
- Reasonable test execution time

**If Tests Fail:**
1. Review failure messages and categorize by area (JSON, async, file I/O)
2. Check for System.Text.Json behavioral changes (see Breaking Changes Catalog)
3. Validate async enumeration code (check System.Linq.Async package integration)
4. Compare results across net10.0, net8.0, net6.0 to isolate .NET 10-specific issues
5. Update test assertions if behavior change is intentional
6. Fix code if tests reveal actual bugs

---

#### Test Project: WindowsTests_x64.csproj

**Purpose:** Validates MdbReader against System.Data.OleDb as reference implementation (x64 architecture)

**Prerequisites:**
- Windows x64 environment
- Microsoft Access Database Engine (ACE) x64 driver installed
- Test MDB files available

**Test Execution:**
```bash
# Run tests for net10.0-windows
dotnet test tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj --logger "console;verbosity=detailed"
```

**Focus Areas:**
- OleDb connection and command execution (validates 15 source incompatible APIs)
- Data reader functionality (field access, column reading)
- Equivalence between MdbReader and OleDb results
- x64-specific behavior

**Expected Results:**
- All tests pass
- OleDb driver loads successfully with System.Data.OleDb 10.0.2
- MdbReader and OleDb produce equivalent results
- No architecture-specific errors

**If Tests Fail:**
1. Check System.Data.OleDb package version (must be 10.0.2)
2. Verify ACE x64 driver is installed and accessible
3. Review OleDb connection string format
4. Check for OleDb API usage errors (see Breaking Changes Catalog for affected APIs)
5. Compare MdbReader and OleDb results to identify discrepancies

---

#### Test Project: WindowsTests_x86.csproj

**Purpose:** Validates MdbReader against System.Data.OleDb (x86 architecture)

**Prerequisites:**
- Windows environment with x86 runtime support
- Microsoft Access Database Engine (ACE) x86 driver installed
- Test MDB files available

**Test Execution:**
```bash
# Run tests for net10.0-windows (x86 runtime)
dotnet test tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj --logger "console;verbosity=detailed"
```

**Focus Areas:**
- Same as x64 version but on x86 architecture
- Validates cross-architecture compatibility

**Expected Results:**
- All tests pass on x86 runtime
- OleDb driver (x86) loads successfully
- Results equivalent to x64 version

---

### Level 3: Solution-Wide Validation

**Executed after all individual tests pass**

#### Full Solution Build

```bash
# Build entire solution for all target frameworks
dotnet build MdbReader.sln

# Alternative: Rebuild from scratch
dotnet clean MdbReader.sln
dotnet build MdbReader.sln
```

**Success Criteria:**
- ? All 6 projects build successfully
- ? No errors across any project or target framework
- ? No unexpected warnings
- ? All multi-targeted projects produce outputs for each framework

---

#### Full Solution Test Suite

```bash
# Run all tests in solution
dotnet test MdbReader.sln --logger "console;verbosity=normal"

# With code coverage (if coverlet configured)
dotnet test MdbReader.sln --collect:"XPlat Code Coverage"
```

**Success Criteria:**
- ? All tests pass across all test projects
- ? No test execution errors
- ? Test coverage maintained (if measured previously)

---

### Level 4: Manual Smoke Testing

**Executed after automated tests pass**

#### Sample Application: MdbCreateJson

**Purpose:** End-to-end validation of MdbReader and JsonModel in real-world scenario

**Test Execution:**
1. Build sample application:
   ```bash
   dotnet build samples\MdbCreateJson\MdbCreateJson.csproj
   ```

2. Run with test MDB file:
   ```bash
   dotnet run --project samples\MdbCreateJson\MdbCreateJson.csproj -- path\to\test.mdb
   ```

3. Validate output:
   - JSON file is created
   - JSON structure is correct
   - Data integrity matches source MDB

**Comparison Test:**
```bash
# Run with net8.0 (baseline)
dotnet run --project samples\MdbCreateJson\MdbCreateJson.csproj --framework net8.0 -- test.mdb
# Save output as baseline.json

# Run with net10.0 (upgraded)
dotnet run --project samples\MdbCreateJson\MdbCreateJson.csproj --framework net10.0 -- test.mdb
# Save output as net10.json

# Compare outputs
# Use JSON diff tool or file comparison
```

**Expected Results:**
- ? Application runs without exceptions
- ? JSON output is generated
- ? JSON structure matches net8.0 baseline
- ? Data accuracy validated

**If Issues Occur:**
- Review JSON serialization differences (System.Text.Json 10.0.2)
- Check MDB reading logic for framework-specific issues
- Validate file I/O operations

---

### Test Execution Order

**All-At-Once Strategy Test Sequence:**

1. **Build Validation** (per-project, but executed in dependency order):
   - MdbReader.csproj (leaf dependency)
   - JsonModel.csproj
   - MdbCreateJson.csproj, MdbReaderTests.csproj, WindowsTests_x64/x86.csproj

2. **Unit Tests** (can run in parallel):
   - MdbReaderTests.csproj (net10.0, net8.0, net6.0)

3. **Integration Tests** (can run in parallel if different machines):
   - WindowsTests_x64.csproj (requires Windows x64)
   - WindowsTests_x86.csproj (requires Windows x86)

4. **Smoke Test**:
   - MdbCreateJson sample application

5. **Solution-Wide Validation**:
   - Full solution build
   - Full solution test suite

---

### Regression Testing

**Prevent Regressions Across Frameworks:**

For multi-targeted projects (MdbReader, JsonModel, MdbReaderTests):
- Run tests for ALL target frameworks, not just net10.0
- Verify net8.0, net7.0, net6.0 still work correctly
- Confirm netstandard2.1 builds (even if not actively tested)

**Validation:**
```bash
# Test all frameworks for MdbReaderTests
dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net10.0
dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net8.0
dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net6.0
```

---

### Performance Validation

**Optional but Recommended:**

**.NET 10.0 Performance Improvements:**
- Generally faster runtime than .NET 8.0
- Improved GC, JIT, and library performance

**Quick Performance Check:**
1. Run MdbReaderTests with timing:
   ```bash
   dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net10.0 --logger "console;verbosity=normal"
   dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net8.0 --logger "console;verbosity=normal"
   ```

2. Compare test execution times
3. Expect net10.0 to be equal or faster

**If Performance Degrades:**
- Profile application to identify bottlenecks
- Review .NET 10.0 breaking changes for behavior changes
- Check for unintended allocations or boxing

---

### Test Failure Triage

**Categorization of Test Failures:**

| Failure Category | Priority | Action |
|------------------|----------|--------|
| **All tests fail** | ?? Critical | Build issue; check compilation errors |
| **JSON tests fail** | ?? High | System.Text.Json behavioral change; review Breaking Changes Catalog |
| **Async tests fail** | ?? High | AsyncEnumerable compatibility; verify System.Linq.Async package |
| **Windows tests fail** | ?? High | OleDb API issues; check System.Data.OleDb package version |
| **Single test fails** | ?? Medium | Isolated issue; investigate specific test |
| **Intermittent failures** | ?? Low | Timing or resource issue; retry and monitor |

**Decision Matrix:**
- **>90% pass rate:** Investigate specific failures, likely minor issues
- **50-90% pass rate:** Systematic issue; review package updates and breaking changes
- **<50% pass rate:** Critical issue; likely build or framework compatibility problem

---

### Validation Checkpoints

**After Atomic Upgrade:**
- [ ] All 6 projects build without errors
- [ ] All multi-targeted projects build for all frameworks
- [ ] No unexpected build warnings

**After Unit Tests:**
- [ ] MdbReaderTests pass on net10.0
- [ ] MdbReaderTests pass on net8.0 and net6.0 (regression check)

**After Integration Tests:**
- [ ] WindowsTests_x64 pass (if Windows x64 available)
- [ ] WindowsTests_x86 pass (if Windows x86 available)

**After Smoke Test:**
- [ ] MdbCreateJson runs successfully
- [ ] JSON output validated

**Final Validation:**
- [ ] Full solution builds
- [ ] Full test suite passes
- [ ] No known issues or regressions

## Risk Management

### High-Level Assessment

**Overall Risk Level: LOW**

The MdbReader solution upgrade presents minimal risk due to:
- Small, well-structured codebase
- No security vulnerabilities
- Clear package upgrade paths
- Comprehensive test coverage
- Multi-targeting safety net for libraries

### Risk Categories

| Risk Area | Level | Description | Mitigation |
|-----------|-------|-------------|------------|
| API Breaking Changes | ?? Medium | 4 binary incompatible APIs (AsyncEnumerable), 32 source incompatible (OleDb) | Monitor compilation, fix as identified; APIs have clear replacements |
| Package Compatibility | ?? Low | 4 packages need update, all have clear .NET 10.0 versions | Update to specified versions during upgrade |
| Build Failures | ?? Low | Multi-targeting reduces risk, simple dependency tree | Fix compilation errors systematically |
| Test Failures | ?? Low | Good test coverage, no major behavioral changes | Run full test suite, address failures |
| Deployment Risk | ?? Low | Multi-targeted libraries maintain backward compatibility | Gradual rollout possible |
| Performance Regression | ?? Low | .NET 10.0 generally improves performance | Validate via existing test suite |

### Specific Risks & Mitigation

#### 1. System.Linq.AsyncEnumerable - Binary Incompatible (High Priority)

**Risk:** 4 occurrences across MdbReader and MdbReaderTests may cause compilation errors.

**Affected Files:**
- Assessment identifies binary incompatibility

**Mitigation:**
- Review uses of AsyncEnumerable during compilation
- Update to System.Linq.Async package if needed
- Validate async enumeration patterns work on net10.0
- Existing package: System.Linq.Async 6.0.* (marked as compatible)

**Expected Outcome:** Likely no code changes needed; package handles compatibility

---

#### 2. System.Data.OleDb APIs - Source Incompatible (Medium Priority)

**Risk:** 30 source incompatible API usages in WindowsTests projects may require recompilation or minor fixes.

**Affected Projects:**
- WindowsTests_x64.csproj (15 occurrences)
- WindowsTests_x86.csproj (15 occurrences)

**APIs Affected:**
- OleDbDataReader.Item, GetOrdinal, GetValues, Read, FieldCount
- OleDbCommand, OleDbConnection constructors and methods

**Mitigation:**
- Update System.Data.OleDb package: 8.0.0 ? 10.0.2
- Recompile and address any API signature changes
- These are test projects, so failures don't impact production code

**Expected Outcome:** Package update resolves compatibility; minimal code changes

---

#### 3. System.Text.Json Behavioral Change (Low Priority)

**Risk:** 1 behavioral change in JsonSerializer.Deserialize may affect deserialization behavior.

**Affected:**
- MdbReaderTests.csproj (1 occurrence)

**Mitigation:**
- Run test suite after upgrade
- Validate JSON deserialization behavior matches expectations
- Review .NET 10.0 release notes for System.Text.Json changes

**Expected Outcome:** Existing tests will catch any behavioral differences

---

#### 4. Multi-Targeting Complexity (Low Priority)

**Risk:** Conditional compilation or conditional package references may not cover net10.0.

**Affected Projects:**
- MdbReader.csproj
- JsonModel.csproj
- MdbReaderTests.csproj

**Mitigation:**
- Review project files for `Condition` attributes on PackageReference elements
- Ensure net10.0 is included in conditional logic
- Test builds for all target frameworks

**Expected Outcome:** Minimal conditional logic expected; straightforward additions

---

### Contingency Plans

#### If Build Fails After Framework Update

**Scenario:** Compilation errors after updating TargetFramework properties

**Actions:**
1. Review error messages for specific API incompatibilities
2. Consult Breaking Changes Catalog section of this plan
3. Update package references if errors relate to framework libraries
4. Check for conditional compilation (`#if NET8_0`) that may need net10.0 variants
5. Consult .NET 10.0 migration documentation for specific API replacements

**Rollback:** Revert TargetFramework changes, restore original state

---

#### If Tests Fail After Upgrade

**Scenario:** Tests pass compilation but fail during execution

**Actions:**
1. Identify which tests fail and categorize by area (serialization, data access, async)
2. Check for behavioral changes in .NET 10.0 release notes
3. Update test expectations if behavior intentionally changed
4. Fix code if tests reveal actual bugs
5. Focus on MdbReaderTests first (core functionality), then Windows tests

**Rollback:** Revert to previous framework version to isolate issue

---

#### If Package Update Causes Conflicts

**Scenario:** NuGet restore fails due to package incompatibilities

**Actions:**
1. Review restore error messages for conflicting package versions
2. Check if transitive dependencies need updates
3. Use `dotnet list package --vulnerable --include-transitive` to identify issues
4. Update conflicting packages to compatible versions
5. Consider using `<PackageReference Update="...">` in Directory.Packages.props if using central package management

**Rollback:** Revert package version changes

---

#### If Performance Degrades

**Scenario:** Application runs slower on .NET 10.0

**Actions:**
1. Profile application to identify bottlenecks
2. Review .NET 10.0 release notes for changed defaults (GC settings, etc.)
3. Check for unintended boxing/allocations with new runtime
4. Validate test suite performance isn't masking real issues

**Rollback:** Not expected, .NET 10.0 generally faster than 8.0

---

### Risk Monitoring During Execution

**Compilation Phase:**
- ? Monitor for API compatibility errors
- ? Track package restore success
- ? Verify all target frameworks build

**Testing Phase:**
- ? Track test pass/fail rates per project
- ? Identify patterns in failures (e.g., all JSON tests fail)
- ? Validate Windows-specific tests on appropriate architecture

**Validation Phase:**
- ? Confirm MdbCreateJson sample runs correctly
- ? Spot-check core MDB reading functionality
- ? Verify no unexpected warnings in build output

## Complexity & Effort Assessment

### Overall Complexity: LOW to MEDIUM

**Factors Contributing to Low Complexity:**
- Small solution (6 projects, 7.2K LOC)
- Shallow dependency tree (max depth 2)
- All projects SDK-style with modern project format
- No legacy frameworks or VB.NET projects
- Clear package ecosystem with known updates
- Comprehensive test coverage

**Factors Contributing to Medium Complexity:**
- Multi-targeting strategy requires careful TargetFrameworks updates
- 52 API compatibility issues to monitor
- Binary incompatibility with AsyncEnumerable
- Windows-specific test projects require validation on correct architecture

### Per-Project Complexity

| Project | Complexity | Dependencies | Risk | Justification |
|---------|------------|--------------|------|---------------|
| **MdbReader.csproj** | ?? Medium | 0 | Low | Core library (6.2K LOC), 3 binary incompatible APIs, multi-targeting; foundational but stable |
| **JsonModel.csproj** | ?? Low | 1 | Low | Small library (94 LOC), depends on MdbReader, simple JSON models, multi-targeting |
| **MdbCreateJson.csproj** | ?? Low | 2 | Low | Sample CLI app (102 LOC), framework replacement (not multi-targeting), straightforward |
| **MdbReaderTests.csproj** | ?? Medium | 2 | Low | Test project (501 LOC), 1 binary incompatible + 2 source incompatible + 1 behavioral change API, multi-targeting |
| **WindowsTests_x64.csproj** | ?? Medium | 1 | Low | Windows test (155 LOC), 15 source incompatible OleDb APIs, framework replacement, architecture-specific |
| **WindowsTests_x86.csproj** | ?? Medium | 1 | Low | Windows test (155 LOC), 15 source incompatible OleDb APIs, framework replacement, architecture-specific |

### Phase Complexity Assessment

#### Phase 0: Prerequisites
**Complexity:** ?? Low
- Verify .NET 10.0 SDK installation (automated check)
- No global.json restrictions expected

#### Phase 1: Atomic Upgrade
**Complexity:** ?? Medium
- Update 6 project files (3 multi-targeting, 3 framework replacement)
- Update 4 packages across multiple projects
- Address 52 API compatibility issues during compilation
- **Estimated Effort:** Medium (requires careful attention to multi-targeting syntax and API fixes)

#### Phase 2: Validation
**Complexity:** ?? Low to ?? Medium
- Run 3 test projects (MdbReaderTests, WindowsTests_x64, WindowsTests_x86)
- Address any test failures from behavioral changes
- **Estimated Effort:** Low if tests pass; Medium if behavioral changes require investigation

#### Phase 3: Verification
**Complexity:** ?? Low
- Smoke test sample application
- Visual confirmation of functionality
- **Estimated Effort:** Low (manual validation)

### Resource Requirements

**Skills Needed:**
- Understanding of .NET multi-targeting syntax
- Familiarity with NuGet package management
- Ability to interpret compilation errors and API compatibility issues
- Knowledge of xUnit test framework
- Basic understanding of MDB file format and System.Data.OleDb (helpful but not critical)

**Parallel Execution Capacity:**
- All file modifications can happen in parallel
- Build process handled by MSBuild (automatic parallelization)
- Test execution can leverage xUnit parallel runners

**Tooling:**
- .NET 10.0 SDK
- IDE with multi-targeting support (Visual Studio 2022 or later, VS Code with C# extension, Rider)
- NuGet CLI or dotnet CLI for package management
- Git for source control

### Dependency Ordering Complexity

**Logical Build Order:** (handled automatically by MSBuild)
1. MdbReader.csproj (leaf dependency)
2. JsonModel.csproj (depends on MdbReader)
3. All consuming projects (applications and tests)

**Complexity Impact:** ?? Low - MSBuild resolves dependencies automatically; no manual orchestration needed

### API Migration Complexity

**Binary Incompatible (4 occurrences):**
- ?? Medium - System.Linq.AsyncEnumerable: Likely handled by System.Linq.Async package

**Source Incompatible (32 occurrences):**
- ?? Medium - System.Data.OleDb APIs: Recompilation required, package update likely resolves

**Behavioral Change (1 occurrence):**
- ?? Low - System.Text.Json: Existing tests will validate behavior

**Overall API Complexity:** ?? Medium (52 total issues, but most resolvable via package updates)

### Multi-Targeting Complexity

**Projects Using Multi-Targeting:** 3 (MdbReader, JsonModel, MdbReaderTests)

**Complexity Factors:**
- ? Append net10.0 to existing TargetFrameworks (not replacing)
- ? Preserves backward compatibility
- ?? Requires validation that conditional package references cover net10.0
- ?? Must build and test each target framework variant

**Complexity Rating:** ?? Medium (syntax straightforward, but requires attention to conditional logic)

### Relative Effort Comparison

**Within This Solution:**
- **Simplest:** MdbCreateJson, JsonModel (small, single concern, framework replacement or minimal logic)
- **Moderate:** MdbReaderTests, WindowsTests (API compatibility issues, multi-targeting or Windows-specific)
- **Most Complex:** MdbReader (core library, largest codebase, binary incompatible APIs, multi-targeting)

**Compared to Typical .NET Upgrades:**
- ?? **Below Average Complexity:** Small solution, modern frameworks, no legacy code
- ?? **Above Average Preparation:** Multi-targeting strategy reduces risk
- ?? **Favorable Conditions:** Comprehensive tests, clear package paths, no security debt

## Source Control Strategy

### Branching Strategy

**Current Branch:** `upgrade-to-NET10-1` (created from `upgrade-to-NET10`)

**Branch Purpose:**
- Dedicated branch for .NET 10.0 upgrade work
- Isolates upgrade changes from main development
- Enables safe experimentation and rollback

**Branch Lifecycle:**
1. ? Created: `upgrade-to-NET10-1` branched from `upgrade-to-NET10`
2. ?? Development: All upgrade changes committed to this branch
3. ?? Review: Pull request created when upgrade complete
4. ? Merge: After review and validation, merge to `upgrade-to-NET10` (or appropriate target branch)

---

### Commit Strategy

**All-At-Once Approach: Single Atomic Commit (Recommended)**

Since All-At-Once strategy updates all projects simultaneously, prefer a single comprehensive commit:

**Commit Message Template:**
```
Upgrade solution to .NET 10.0

- Update all projects to target .NET 10.0 (3 multi-targeted, 3 replaced)
  - MdbReader, JsonModel, MdbReaderTests: Add net10.0 to existing targets
  - MdbCreateJson: net8.0 ? net10.0
  - WindowsTests_x64/x86: net8.0-windows ? net10.0-windows
  
- Update NuGet packages for .NET 10.0 compatibility:
  - System.Collections.Immutable: 8.0.0 ? 10.0.2
  - System.Data.OleDb: 8.0.0 ? 10.0.2
  - System.Text.Encoding.CodePages: 8.0.0 ? 10.0.2
  - System.Text.Json: 8.0.3 ? 10.0.2
  
- Remove redundant System.Threading.Tasks.Parallel package (included in framework)

- Validated:
  - All projects build successfully
  - All tests pass on net10.0
  - No regressions on net8.0/net6.0

Resolves #<issue-number>
```

**Single Commit Advantages:**
- ? Atomic change - solution works or doesn't as a unit
- ? Easy to revert if issues discovered
- ? Clean git history
- ? Aligns with All-At-Once strategy
- ? Simplifies code review (single comprehensive PR)

---

### Alternative: Multi-Commit Approach

**If single commit too large or iterative development preferred:**

**Commit Sequence:**

1. **Commit 1: Update project target frameworks**
   ```
   Update project target frameworks to .NET 10.0
   
   - Multi-targeted projects: Add net10.0 to TargetFrameworks
   - Single-target projects: Replace TargetFramework with net10.0
   ```

2. **Commit 2: Update NuGet packages**
   ```
   Update NuGet packages for .NET 10.0 compatibility
   
   - System.Collections.Immutable: 8.0.0 ? 10.0.2
   - System.Data.OleDb: 8.0.0 ? 10.0.2
   - System.Text.Encoding.CodePages: 8.0.0 ? 10.0.2
   - System.Text.Json: 8.0.3 ? 10.0.2
   - Remove System.Threading.Tasks.Parallel (redundant)
   ```

3. **Commit 3: Fix compilation errors (if any)**
   ```
   Fix compilation errors for .NET 10.0
   
   - [Specific fixes if code changes needed]
   ```

4. **Commit 4: Address test failures (if any)**
   ```
   Fix test failures for .NET 10.0
   
   - [Specific test fixes if needed]
   ```

**Multi-Commit Considerations:**
- Each commit should leave solution in buildable state (if possible)
- Use `--no-verify` if pre-commit hooks require passing tests
- Smaller commits easier to review individually
- More complex to revert (need to revert sequence)

---

### Commit Best Practices

**What to Include in Commits:**
- ? All project file changes (*.csproj)
- ? Any code changes (if compilation fixes needed)
- ? Any test changes (if behavioral changes require assertion updates)
- ? Documentation updates (if README or docs reference framework version)

**What NOT to Include:**
- ? `bin/` and `obj/` folders (gitignored)
- ? User-specific IDE settings (`.vs/`, `.idea/`, unless project-standard)
- ? NuGet package cache files
- ? Test result files (unless documenting baseline)

**Verification Before Commit:**
```bash
# Check what's staged
git status
git diff --staged

# Verify solution builds
dotnet build MdbReader.sln

# Verify tests pass
dotnet test MdbReader.sln

# Commit
git add .
git commit -m "..."
```

---

### Pull Request Strategy

**When Upgrade Complete:**

1. **Push branch to remote:**
   ```bash
   git push origin upgrade-to-NET10-1
   ```

2. **Create Pull Request:**
   - **Title:** "Upgrade to .NET 10.0"
   - **Description:** Include migration summary, risks addressed, validation performed
   - **Link:** Reference planning documentation and assessment

**PR Description Template:**
```markdown
## .NET 10.0 Upgrade

### Summary
Upgrades MdbReader solution from .NET 6/7/8 to .NET 10.0 (LTS).

### Scope
- **6 projects upgraded**
- **3 projects** (MdbReader, JsonModel, MdbReaderTests): Multi-targeted (added net10.0)
- **3 projects** (MdbCreateJson, WindowsTests_x64/x86): Framework replaced (net8.0/net8.0-windows ? net10.0/net10.0-windows)

### Package Updates
- System.Collections.Immutable: 8.0.0 ? 10.0.2
- System.Data.OleDb: 8.0.0 ? 10.0.2
- System.Text.Encoding.CodePages: 8.0.0 ? 10.0.2
- System.Text.Json: 8.0.3 ? 10.0.2
- Removed System.Threading.Tasks.Parallel (redundant with framework)

### Breaking Changes Addressed
- System.Linq.AsyncEnumerable binary incompatibility: Resolved via System.Linq.Async package
- System.Data.OleDb API source incompatibility: Resolved via package update to 10.0.2
- System.Text.Json behavioral change: Validated via existing tests

### Validation
- ? All projects build successfully for net10.0
- ? All tests pass on net10.0 (MdbReaderTests, WindowsTests_x64/x86)
- ? No regressions on net8.0 and net6.0
- ? MdbCreateJson sample application runs correctly
- ? No new build warnings

### Documentation
- Assessment: `.github/upgrades/assessment.md`
- Plan: `.github/upgrades/plan.md`

### Testing Notes
[Include any manual testing performed, test results summary, known issues]

### Deployment Considerations
- Multi-targeted libraries maintain backward compatibility
- Applications can be deployed to .NET 10.0 runtime immediately
- No known breaking changes for library consumers
```

3. **Code Review Checklist:**
   - [ ] All project files updated correctly (TargetFramework/TargetFrameworks)
   - [ ] Package versions updated to specified versions
   - [ ] No unintended code changes
   - [ ] Build passes in CI/CD (if configured)
   - [ ] Tests pass in CI/CD
   - [ ] Documentation updated (if framework version referenced)

---

### Review and Merge Process

**Review Criteria:**
1. **Technical Review:**
   - Verify project file changes are correct
   - Confirm package updates align with plan
   - Review any code changes for correctness
   - Check test results

2. **Validation Review:**
   - CI/CD pipeline passes (if configured)
   - Manual testing results documented
   - No unexpected warnings or errors

3. **Approval:**
   - At least one approving review
   - All CI checks pass

**Merge Strategy:**
- **Recommended:** Squash and merge (creates single commit on target branch)
- **Alternative:** Merge commit (preserves commit history)
- **Not Recommended:** Rebase and merge (can complicate history for large change)

**After Merge:**
```bash
# Update local main branch (or target branch)
git checkout upgrade-to-NET10
git pull origin upgrade-to-NET10

# Optionally delete upgrade branch
git branch -d upgrade-to-NET10-1
git push origin --delete upgrade-to-NET10-1
```

---

### Rollback Strategy

**If Issues Discovered After Merge:**

**Option 1: Revert Merge Commit**
```bash
# Find merge commit SHA
git log --oneline

# Revert the merge
git revert -m 1 <merge-commit-sha>
git push origin upgrade-to-NET10
```

**Option 2: Create Fix-Forward Commit**
```bash
# Fix issues in new commit
# ... make changes ...
git add .
git commit -m "Fix .NET 10.0 upgrade issue: [description]"
git push origin upgrade-to-NET10
```

**Option 3: Branch Rollback**
```bash
# Reset to commit before merge (DESTRUCTIVE - use with caution)
git reset --hard <commit-before-merge>
git push origin upgrade-to-NET10 --force
```

**Recommendation:** Prefer fix-forward commits unless critical production issue requires immediate rollback.

---

### Continuous Integration Considerations

**If CI/CD Pipeline Configured:**

**CI Pipeline Should:**
- Build all projects for all target frameworks
- Run all tests
- Check for build warnings
- Validate package restore
- Generate test coverage report (optional)

**Update CI Configuration (if needed):**
- Ensure .NET 10.0 SDK installed on build agents
- Update build scripts to include net10.0 targets
- Update test execution to cover net10.0

**Example Azure Pipelines YAML:**
```yaml
trigger:
  branches:
    include:
      - upgrade-to-NET10-1

pool:
  vmImage: 'windows-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: UseDotNet@2
  displayName: 'Install .NET 10.0 SDK'
  inputs:
    version: '10.0.x'

- task: DotNetCoreCLI@2
  displayName: 'Restore packages'
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  displayName: 'Build solution'
  inputs:
    command: 'build'
    projects: 'MdbReader.sln'
    arguments: '--configuration $(buildConfiguration)'

- task: DotNetCoreCLI@2
  displayName: 'Run tests'
  inputs:
    command: 'test'
    projects: '**/*Tests.csproj'
    arguments: '--configuration $(buildConfiguration) --logger trx'
```

---

### Documentation Updates

**Files to Update (if applicable):**
- `README.md` - Update framework version references
- `CHANGELOG.md` - Add entry for .NET 10.0 upgrade
- `.github/upgrades/assessment.md` - Already generated
- `.github/upgrades/plan.md` - Already generated
- Developer documentation - Update prerequisites

**Example README Update:**
```markdown
## Requirements

- .NET 10.0 SDK or later
  - For library usage: .NET 10.0, 8.0, 7.0, 6.0, or .NET Standard 2.1
  - For sample application: .NET 10.0
```

## Success Criteria

### Technical Criteria

The .NET 10.0 upgrade is technically successful when all the following criteria are met:

#### ? Project Migration Criteria

**All Projects Migrated:**
- [ ] **MdbReader.csproj** - TargetFrameworks includes net10.0
- [ ] **JsonModel.csproj** - TargetFrameworks includes net10.0
- [ ] **MdbCreateJson.csproj** - TargetFramework is net10.0
- [ ] **MdbReaderTests.csproj** - TargetFrameworks includes net10.0
- [ ] **WindowsTests_x64.csproj** - TargetFramework is net10.0-windows
- [ ] **WindowsTests_x86.csproj** - TargetFramework is net10.0-windows

**Multi-Targeting Validated:**
- [ ] Multi-targeted projects preserve existing frameworks (net8.0, net7.0, net6.0, netstandard2.1)
- [ ] net10.0 added as additional target, not replacement
- [ ] All target frameworks build successfully

---

#### ? Package Update Criteria

**All Required Package Updates Applied:**
- [ ] **System.Collections.Immutable** updated to 10.0.2 (MdbReader.csproj)
- [ ] **System.Data.OleDb** updated to 10.0.2 (WindowsTests_x64/x86.csproj)
- [ ] **System.Text.Encoding.CodePages** updated to 10.0.2 (MdbReader.csproj)
- [ ] **System.Text.Json** updated to 10.0.2 (JsonModel.csproj)

**Optional Cleanup:**
- [ ] System.Threading.Tasks.Parallel removed from test projects (if applicable)

**No Package Conflicts:**
- [ ] `dotnet restore` completes without errors for all projects
- [ ] No package version conflicts
- [ ] No vulnerable packages: `dotnet list package --vulnerable` shows no vulnerabilities

---

#### ? Build Criteria

**Successful Compilation:**
- [ ] Full solution builds: `dotnet build MdbReader.sln` succeeds
- [ ] No compilation errors across any project
- [ ] No new build warnings (or warnings understood and documented)

**Per-Project Build Validation:**
- [ ] Each project builds for net10.0 target individually
- [ ] Multi-targeted projects build for all frameworks

**Framework-Specific Build:**
- [ ] net10.0 builds succeed
- [ ] net8.0 builds succeed (regression check for multi-targeted projects)
- [ ] net7.0 builds succeed (regression check for multi-targeted projects)
- [ ] net6.0 builds succeed (regression check for multi-targeted projects)
- [ ] netstandard2.1 builds succeed (regression check for multi-targeted projects)

---

#### ? Test Criteria

**All Tests Pass:**
- [ ] **MdbReaderTests** (net10.0): All tests pass
- [ ] **MdbReaderTests** (net8.0, net6.0): All tests pass (no regressions)
- [ ] **WindowsTests_x64** (net10.0-windows): All tests pass
- [ ] **WindowsTests_x86** (net10.0-windows): All tests pass

**Full Solution Test Suite:**
- [ ] `dotnet test MdbReader.sln` succeeds with 100% pass rate

**Test Coverage:**
- [ ] Test coverage maintained (if measured previously)
- [ ] No tests skipped unexpectedly

---

#### ? API Compatibility Criteria

**Breaking Changes Addressed:**
- [ ] **AsyncEnumerable** binary incompatibility resolved (builds without errors)
- [ ] **OleDb APIs** source incompatibility resolved (builds without errors)
- [ ] **System.Text.Json** behavioral change validated (tests pass)
- [ ] No unexpected API errors in compilation output

**Validation:**
- [ ] Async enumeration code compiles and runs correctly
- [ ] OleDb data access works correctly in Windows tests
- [ ] JSON serialization/deserialization behavior matches expectations

---

#### ? Functional Validation Criteria

**Sample Application:**
- [ ] **MdbCreateJson** builds successfully
- [ ] **MdbCreateJson** runs without exceptions
- [ ] JSON output is generated correctly
- [ ] Output matches net8.0 baseline (structure and data integrity)

**Core Functionality:**
- [ ] MDB files are read correctly
- [ ] JSON models serialize/deserialize correctly
- [ ] Async operations complete successfully
- [ ] No functional regressions identified

---

### Quality Criteria

#### ? Code Quality

**No Technical Debt Introduced:**
- [ ] No commented-out code added
- [ ] No TODO/HACK comments introduced
- [ ] Code style consistent with existing codebase
- [ ] No dead code or unused using directives

**Clean Implementation:**
- [ ] Changes are minimal (only necessary updates)
- [ ] No unintended code changes
- [ ] Project files clean and readable

---

#### ? Documentation Quality

**Planning Documentation:**
- [ ] Assessment.md complete and accurate
- [ ] Plan.md complete and describes strategy
- [ ] Breaking changes documented

**Code Documentation:**
- [ ] XML documentation comments updated (if framework-specific)
- [ ] README.md updated with .NET 10.0 requirements
- [ ] CHANGELOG.md updated (if maintained)

**Developer Documentation:**
- [ ] Prerequisites documented (.NET 10.0 SDK)
- [ ] Build instructions accurate
- [ ] Known issues documented (if any)

---

#### ? Test Coverage Quality

**Comprehensive Testing:**
- [ ] All critical paths tested
- [ ] Breaking changes validated via tests
- [ ] Multi-framework testing performed
- [ ] Windows-specific functionality validated (x64 and x86)

**Test Quality:**
- [ ] No flaky tests introduced
- [ ] Test execution time reasonable
- [ ] Test output clear and informative

---

### Process Criteria

#### ? All-At-Once Strategy Execution

**Strategy Principles Followed:**
- [ ] All project updates performed simultaneously (atomic operation)
- [ ] All package updates applied in single pass
- [ ] No intermediate mixed-framework states
- [ ] Single coordinated validation

**Multi-Targeting Strategy:**
- [ ] Correct multi-targeting syntax used
- [ ] Append strategy applied (not replace) for 3 projects
- [ ] Replace strategy applied for 3 projects
- [ ] Conditional package references reviewed

---

#### ? Source Control Quality

**Clean Commit History:**
- [ ] Commits are well-structured (atomic or single comprehensive commit)
- [ ] Commit messages are descriptive
- [ ] No unintended files committed
- [ ] Git history clean and reviewable

**Branch Management:**
- [ ] Work performed on `upgrade-to-NET10-1` branch
- [ ] Branch up-to-date with source branch
- [ ] No merge conflicts

---

#### ? Review and Approval

**Pull Request:**
- [ ] PR created with comprehensive description
- [ ] Assessment and plan linked in PR
- [ ] Validation results documented
- [ ] Code review completed
- [ ] All review comments addressed

**Approvals:**
- [ ] At least one approving review
- [ ] CI/CD checks pass (if configured)
- [ ] No blocking concerns raised

---

### Deployment Criteria (Future)

**Readiness for Deployment:**
- [ ] .NET 10.0 runtime available in target environments
- [ ] Deployment documentation updated
- [ ] Rollback plan documented
- [ ] Stakeholders informed of upgrade

**Library Compatibility:**
- [ ] Multi-targeted libraries compatible with .NET 10.0, 8.0, 7.0, 6.0, Standard 2.1
- [ ] NuGet package version incremented (if libraries published)
- [ ] Release notes prepared

---

### Definition of Done

**The .NET 10.0 upgrade is complete when:**

1. ? **All Technical Criteria Met:**
   - All 6 projects migrated
   - All 4 package updates applied
   - All projects build successfully
   - All tests pass

2. ? **All Quality Criteria Met:**
   - Code quality maintained
   - Documentation updated
   - Test coverage maintained

3. ? **All Process Criteria Met:**
   - All-At-Once strategy executed correctly
   - Source control clean
   - Code review approved

4. ? **Pull Request Merged:**
   - PR approved and merged to target branch
   - Upgrade branch cleaned up (optional)

5. ? **Validation Confirmed:**
   - Post-merge CI/CD passes
   - No issues reported
   - Solution stable

---

### Post-Upgrade Monitoring

**After Upgrade Merged:**

**Short-Term (First Week):**
- [ ] Monitor for unexpected issues
- [ ] Validate CI/CD pipeline stability
- [ ] Confirm no performance regressions
- [ ] Address any user-reported issues

**Medium-Term (First Month):**
- [ ] Validate .NET 10.0-specific features work correctly
- [ ] Monitor for any delayed compatibility issues
- [ ] Consider removing older target frameworks (net7.0?) after validation

**Long-Term:**
- [ ] Plan for future .NET updates
- [ ] Document lessons learned
- [ ] Update upgrade processes based on experience

---

### Acceptance Statement

**The MdbReader solution .NET 10.0 upgrade is SUCCESSFUL when:**

> All 6 projects target .NET 10.0 (via multi-targeting or framework replacement), all 4 required NuGet packages are updated to version 10.0.2, the entire solution builds without errors, all tests pass on net10.0 (and existing frameworks for multi-targeted projects), and the upgrade is merged to the target branch with approval.

**Sign-off:**
- [ ] Technical Lead approved
- [ ] Code review completed
- [ ] Testing validated
- [ ] Upgrade merged
