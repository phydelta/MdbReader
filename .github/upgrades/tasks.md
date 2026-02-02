# .NET 10.0 Upgrade - Execution Tasks

**Solution:** MdbReader.sln  
**Strategy:** All-At-Once (Atomic Upgrade)  
**Branch:** upgrade-to-NET10-1  
**Started:** [To be filled during execution]  
**Completed:** [To be filled when complete]

---

## Progress Dashboard

**Overall Progress:** 0/12 tasks complete (0%)

**Phase Status:**
- ?? Phase 0: Prerequisites - Not Started
- ? Phase 1: Atomic Upgrade - Not Started
- ? Phase 2: Validation - Not Started
- ? Phase 3: Finalization - Not Started

---

## Task List

### Phase 0: Prerequisites

#### [?] TASK-001: Verify .NET 10.0 SDK Installation
**Priority:** Critical  
**Estimated Time:** 2 minutes  

**Actions:**
- [?] (1) Run command: `dotnet --list-sdks`
- [ ] (2) Verify .NET 10.0.x SDK is listed in output
- [ ] (3) If not installed, download and install from https://dotnet.microsoft.com/download/dotnet/10.0

**Success Criteria:**
- .NET 10.0 SDK is installed and available on the system

**References:** Plan §Prerequisites Verification

---

#### [ ] TASK-002: Validate No Global.json Restrictions
**Priority:** High  
**Estimated Time:** 2 minutes  

**Actions:**
- [ ] (1) Search for global.json files in solution: `Get-ChildItem -Path "D:\github\MdbReader" -Filter "global.json" -Recurse`
- [ ] (2) If global.json exists, open and check `sdk.version` property
- [ ] (3) Verify SDK version allows .NET 10.0 (no restrictions or version compatible)
- [ ] (4) If restricted, update or remove global.json restriction

**Success Criteria:**
- No global.json restrictions blocking .NET 10.0 SDK usage

**References:** Plan §Prerequisites Verification

---

### Phase 1: Atomic Upgrade

#### [ ] TASK-003: Update MdbReader.csproj Target Frameworks
**Priority:** Critical  
**Estimated Time:** 3 minutes  
**Project:** src\MdbReader\MdbReader.csproj

**Actions:**
- [ ] (1) Open file: src\MdbReader\MdbReader.csproj
- [ ] (2) Locate `<TargetFrameworks>` element (currently: net8.0;net7.0;net6.0;netstandard2.1)
- [ ] (3) Update to: `<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1;net10.0</TargetFrameworks>`
- [ ] (4) Save file
- [ ] (5) Verify change: Confirm net10.0 added to existing frameworks

**Success Criteria:**
- TargetFrameworks includes net10.0 alongside existing frameworks
- File syntax is valid XML

**References:** Plan §Project: src\MdbReader\MdbReader.csproj (Framework Update)

---

#### [ ] TASK-004: Update MdbReader.csproj Package References
**Priority:** Critical  
**Estimated Time:** 3 minutes  
**Project:** src\MdbReader\MdbReader.csproj

**Actions:**
- [ ] (1) In src\MdbReader\MdbReader.csproj, locate PackageReference for System.Collections.Immutable
- [ ] (2) Update Version attribute from "8.0.0" to "10.0.2"
- [ ] (3) Locate PackageReference for System.Text.Encoding.CodePages
- [ ] (4) Update Version attribute from "8.0.0" to "10.0.2"
- [ ] (5) Save file
- [ ] (6) Run: `dotnet restore src\MdbReader\MdbReader.csproj`
- [ ] (7) Verify no restore errors

**Success Criteria:**
- System.Collections.Immutable version is 10.0.2
- System.Text.Encoding.CodePages version is 10.0.2
- Package restore succeeds

**References:** Plan §Package Update Reference (MdbReader.csproj)

---

#### [ ] TASK-005: Update JsonModel.csproj Target Frameworks
**Priority:** Critical  
**Estimated Time:** 3 minutes  
**Project:** src\JsonModel\JsonModel.csproj

**Actions:**
- [ ] (1) Open file: src\JsonModel\JsonModel.csproj
- [ ] (2) Locate `<TargetFrameworks>` element (currently: net8.0;net7.0;net6.0;netstandard2.1)
- [ ] (3) Update to: `<TargetFrameworks>net8.0;net7.0;net6.0;netstandard2.1;net10.0</TargetFrameworks>`
- [ ] (4) Save file

**Success Criteria:**
- TargetFrameworks includes net10.0 alongside existing frameworks

**References:** Plan §Project: src\JsonModel\JsonModel.csproj (Framework Update)

---

#### [ ] TASK-006: Update JsonModel.csproj Package References
**Priority:** Critical  
**Estimated Time:** 3 minutes  
**Project:** src\JsonModel\JsonModel.csproj

**Actions:**
- [ ] (1) In src\JsonModel\JsonModel.csproj, locate PackageReference for System.Text.Json
- [ ] (2) Update Version attribute from "8.0.3" to "10.0.2"
- [ ] (3) Save file
- [ ] (4) Run: `dotnet restore src\JsonModel\JsonModel.csproj`
- [ ] (5) Verify no restore errors

**Success Criteria:**
- System.Text.Json version is 10.0.2
- Package restore succeeds

**References:** Plan §Package Update Reference (JsonModel.csproj)

---

#### [ ] TASK-007: Update MdbCreateJson.csproj Target Framework
**Priority:** High  
**Estimated Time:** 2 minutes  
**Project:** samples\MdbCreateJson\MdbCreateJson.csproj

**Actions:**
- [ ] (1) Open file: samples\MdbCreateJson\MdbCreateJson.csproj
- [ ] (2) Locate `<TargetFramework>` element (currently: net8.0)
- [ ] (3) Update to: `<TargetFramework>net10.0</TargetFramework>`
- [ ] (4) Save file
- [ ] (5) Run: `dotnet restore samples\MdbCreateJson\MdbCreateJson.csproj`

**Success Criteria:**
- TargetFramework is net10.0 (replaced, not multi-targeting)
- Package restore succeeds

**References:** Plan §Project: samples\MdbCreateJson\MdbCreateJson.csproj (Framework Update)

---

#### [ ] TASK-008: Update MdbReaderTests.csproj Target Frameworks
**Priority:** Critical  
**Estimated Time:** 3 minutes  
**Project:** tests\MdbReaderTests\MdbReaderTests.csproj

**Actions:**
- [ ] (1) Open file: tests\MdbReaderTests\MdbReaderTests.csproj
- [ ] (2) Locate `<TargetFrameworks>` element (currently: net8.0;net6.0)
- [ ] (3) Update to: `<TargetFrameworks>net8.0;net6.0;net10.0</TargetFrameworks>`
- [ ] (4) Save file
- [ ] (5) Run: `dotnet restore tests\MdbReaderTests\MdbReaderTests.csproj`

**Success Criteria:**
- TargetFrameworks includes net10.0 alongside net8.0 and net6.0
- Package restore succeeds

**References:** Plan §Project: tests\MdbReaderTests\MdbReaderTests.csproj (Framework Update)

---

#### [ ] TASK-009: Update WindowsTests_x64.csproj
**Priority:** High  
**Estimated Time:** 4 minutes  
**Project:** tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj

**Actions:**
- [ ] (1) Open file: tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj
- [ ] (2) Locate `<TargetFramework>` element (currently: net8.0-windows)
- [ ] (3) Update to: `<TargetFramework>net10.0-windows</TargetFramework>`
- [ ] (4) Locate PackageReference for System.Data.OleDb
- [ ] (5) Update Version attribute from "8.0.0" to "10.0.2"
- [ ] (6) Save file
- [ ] (7) Run: `dotnet restore tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj`

**Success Criteria:**
- TargetFramework is net10.0-windows
- System.Data.OleDb version is 10.0.2
- Package restore succeeds

**References:** Plan §Project: tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj

---

#### [ ] TASK-010: Update WindowsTests_x86.csproj
**Priority:** High  
**Estimated Time:** 4 minutes  
**Project:** tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj

**Actions:**
- [ ] (1) Open file: tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj
- [ ] (2) Locate `<TargetFramework>` element (currently: net8.0-windows)
- [ ] (3) Update to: `<TargetFramework>net10.0-windows</TargetFramework>`
- [ ] (4) Locate PackageReference for System.Data.OleDb
- [ ] (5) Update Version attribute from "8.0.0" to "10.0.2"
- [ ] (6) Save file
- [ ] (7) Run: `dotnet restore tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj`

**Success Criteria:**
- TargetFramework is net10.0-windows
- System.Data.OleDb version is 10.0.2
- Package restore succeeds

**References:** Plan §Project: tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj

---

#### [ ] TASK-011: Build and Validate Entire Solution
**Priority:** Critical  
**Estimated Time:** 5 minutes  

**Actions:**
- [ ] (1) Clean solution: `dotnet clean D:\github\MdbReader\MdbReader.sln`
- [ ] (2) Build entire solution: `dotnet build D:\github\MdbReader\MdbReader.sln`
- [ ] (3) Review build output for errors
- [ ] (4) Review build output for warnings
- [ ] (5) If compilation errors occur, address per Breaking Changes Catalog (Plan §Breaking Changes Catalog)
- [ ] (6) Verify all 6 projects built successfully
- [ ] (7) Verify all target frameworks built (net10.0, net8.0, net7.0, net6.0, netstandard2.1)

**Success Criteria:**
- Solution builds with 0 errors
- All projects compiled successfully
- No unexpected warnings
- All multi-targeted frameworks built

**References:** Plan §Testing & Validation Strategy (Level 1)

---

### Phase 2: Validation

#### [ ] TASK-012: Run All Tests
**Priority:** Critical  
**Estimated Time:** 5 minutes  

**Actions:**
- [ ] (1) Run MdbReaderTests for net10.0: `dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net10.0 --logger "console;verbosity=normal"`
- [ ] (2) Verify all tests pass (100% pass rate expected)
- [ ] (3) Run MdbReaderTests for net8.0 (regression): `dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net8.0 --logger "console;verbosity=normal"`
- [ ] (4) Run MdbReaderTests for net6.0 (regression): `dotnet test tests\MdbReaderTests\MdbReaderTests.csproj -f net6.0 --logger "console;verbosity=normal"`
- [ ] (5) Run full solution test suite: `dotnet test D:\github\MdbReader\MdbReader.sln --logger "console;verbosity=normal"`
- [ ] (6) If test failures occur, categorize and address per Plan §Testing & Validation Strategy (Test Failure Triage)

**Success Criteria:**
- All tests pass on net10.0
- All tests pass on net8.0 and net6.0 (no regressions)
- 100% test pass rate across solution

**References:** Plan §Testing & Validation Strategy (Level 2)

**Note:** WindowsTests require Windows environment with ACE drivers. If not available, document as limitation.

---

### Phase 3: Finalization

#### [ ] TASK-013: Commit Changes
**Priority:** High  
**Estimated Time:** 3 minutes  

**Actions:**
- [ ] (1) Review changes: `git status`
- [ ] (2) Stage all project file changes: `git add *.csproj`
- [ ] (3) Verify staged changes: `git diff --staged`
- [ ] (4) Commit with message:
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

- Validated:
  - All projects build successfully
  - All tests pass on net10.0
  - No regressions on net8.0/net6.0
```
- [ ] (5) Execute commit: `git commit`
- [ ] (6) Verify commit succeeded: `git log -1`

**Success Criteria:**
- All changes committed successfully
- Commit message follows template
- Git history clean

**References:** Plan §Source Control Strategy (Commit Strategy)

---

#### [ ] TASK-014: Final Validation and Summary
**Priority:** Medium  
**Estimated Time:** 3 minutes  

**Actions:**
- [ ] (1) Verify all tasks marked complete
- [ ] (2) Review Success Criteria checklist (Plan §Success Criteria)
- [ ] (3) Document any known issues or limitations
- [ ] (4) Prepare summary of upgrade:
  - Projects upgraded: 6/6
  - Packages updated: 4/4
  - Tests passing: [percentage]
  - Known issues: [list or "None"]
- [ ] (5) Update this tasks.md file with completion timestamp

**Success Criteria:**
- All critical tasks complete
- Upgrade meets Definition of Done (Plan §Success Criteria)
- Solution stable and functional

**References:** Plan §Success Criteria

---

## Execution Log

### Session 1: [Date/Time]
[To be filled during execution]

---

## Notes and Issues

[Document any issues encountered, workarounds applied, or deviations from plan]

---

## References

- **Assessment:** `.github/upgrades/assessment.md`
- **Plan:** `.github/upgrades/plan.md`
- **Solution:** `D:\github\MdbReader\MdbReader.sln`
- **Branch:** `upgrade-to-NET10-1`