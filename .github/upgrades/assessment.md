# Projects and dependencies analysis

This document provides a comprehensive overview of the projects and their dependencies in the context of upgrading to .NETCoreApp,Version=v10.0.

## Table of Contents

- [Executive Summary](#executive-Summary)
  - [Highlevel Metrics](#highlevel-metrics)
  - [Projects Compatibility](#projects-compatibility)
  - [Package Compatibility](#package-compatibility)
  - [API Compatibility](#api-compatibility)
- [Aggregate NuGet packages details](#aggregate-nuget-packages-details)
- [Top API Migration Challenges](#top-api-migration-challenges)
  - [Technologies and Features](#technologies-and-features)
  - [Most Frequent API Issues](#most-frequent-api-issues)
- [Projects Relationship Graph](#projects-relationship-graph)
- [Project Details](#project-details)

  - [samples\MdbCreateJson\MdbCreateJson.csproj](#samplesmdbcreatejsonmdbcreatejsoncsproj)
  - [src\JsonModel\JsonModel.csproj](#srcjsonmodeljsonmodelcsproj)
  - [src\MdbReader\MdbReader.csproj](#srcmdbreadermdbreadercsproj)
  - [tests\MdbReaderTests\MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)
  - [tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)
  - [tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj)


## Executive Summary

### Highlevel Metrics

| Metric | Count | Status |
| :--- | :---: | :--- |
| Total Projects | 6 | All require upgrade |
| Total NuGet Packages | 16 | 4 need upgrade |
| Total Code Files | 75 |  |
| Total Code Files with Incidents | 10 |  |
| Total Lines of Code | 7221 |  |
| Total Number of Issues | 52 |  |
| Estimated LOC to modify | 37+ | at least 0,5% of codebase |

### Projects Compatibility

| Project | Target Framework | Difficulty | Package Issues | API Issues | Est. LOC Impact | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [samples\MdbCreateJson\MdbCreateJson.csproj](#samplesmdbcreatejsonmdbcreatejsoncsproj) | net8.0 | 🟢 Low | 0 | 0 |  | DotNetCoreApp, Sdk Style = True |
| [src\JsonModel\JsonModel.csproj](#srcjsonmodeljsonmodelcsproj) | net8.0;net7.0;net6.0;netstandard2.1 | 🟢 Low | 2 | 0 |  | ClassLibrary, Sdk Style = True |
| [src\MdbReader\MdbReader.csproj](#srcmdbreadermdbreadercsproj) | net8.0;net7.0;net6.0;netstandard2.1 | 🟢 Low | 2 | 3 | 3+ | ClassLibrary, Sdk Style = True |
| [tests\MdbReaderTests\MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj) | net8.0;net6.0 | 🟢 Low | 1 | 4 | 4+ | DotNetCoreApp, Sdk Style = True |
| [tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj) | net8.0-windows | 🟢 Low | 2 | 15 | 15+ | DotNetCoreApp, Sdk Style = True |
| [tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | net8.0-windows | 🟢 Low | 2 | 15 | 15+ | DotNetCoreApp, Sdk Style = True |

### Package Compatibility

| Status | Count | Percentage |
| :--- | :---: | :---: |
| ✅ Compatible | 12 | 75,0% |
| ⚠️ Incompatible | 0 | 0,0% |
| 🔄 Upgrade Recommended | 4 | 25,0% |
| ***Total NuGet Packages*** | ***16*** | ***100%*** |

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 4 | High - Require code changes |
| 🟡 Source Incompatible | 32 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 1 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 11337 |  |
| ***Total APIs Analyzed*** | ***11374*** |  |

## Aggregate NuGet packages details

| Package | Current Version | Suggested Version | Projects | Description |
| :--- | :---: | :---: | :--- | :--- |
| FluentAssertions | 6.12.0 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| Microsoft.CodeAnalysis.CSharp.Workspaces | 4.10.0 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| Microsoft.CodeAnalysis.NetAnalyzers | 8.0.0 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| Microsoft.NET.Test.Sdk | 17.10.0 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| MMKiwi.Collections | 0.2.* |  | [MdbReader.csproj](#srcmdbreadermdbreadercsproj) | ✅Compatible |
| NetEscapades.EnumGenerators | 1.0.0-beta07 |  | [MdbReader.csproj](#srcmdbreadermdbreadercsproj) | ✅Compatible |
| PolySharp | 1.14.1 |  | [JsonModel.csproj](#srcjsonmodeljsonmodelcsproj)<br/>[MdbReader.csproj](#srcmdbreadermdbreadercsproj)<br/>[MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| System.Collections.Immutable | 8.0.0 | 10.0.2 | [MdbReader.csproj](#srcmdbreadermdbreadercsproj) | NuGet package upgrade is recommended |
| System.Data.OleDb | 8.0.0 | 10.0.2 | [WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | NuGet package upgrade is recommended |
| System.Linq.Async | 6.0.* |  | [MdbReader.csproj](#srcmdbreadermdbreadercsproj)<br/>[MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| System.Text.Encoding.CodePages | 8.0.0 | 10.0.2 | [MdbReader.csproj](#srcmdbreadermdbreadercsproj) | NuGet package upgrade is recommended |
| System.Text.Json | 8.0.3 | 10.0.2 | [JsonModel.csproj](#srcjsonmodeljsonmodelcsproj) | NuGet package upgrade is recommended |
| System.Threading.Tasks.Parallel | 4.3.* |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | NuGet package functionality is included with framework reference |
| xunit | 2.8.1 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| xunit.runner.utility | 2.8.1 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |
| xunit.runner.visualstudio | 2.8.1 |  | [MdbReaderTests.csproj](#testsmdbreadertestsmdbreadertestscsproj)<br/>[WindowsTests_x64.csproj](#testsmdbwindowsteststests_x64windowstests_x64csproj)<br/>[WindowsTests_x86.csproj](#testsmdbwindowsteststests_x86windowstests_x86csproj) | ✅Compatible |

## Top API Migration Challenges

### Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |

### Most Frequent API Issues

| API | Count | Percentage | Category |
| :--- | :---: | :---: | :--- |
| P:System.Data.OleDb.OleDbDataReader.Item(System.String) | 8 | 21,6% | Source Incompatible |
| T:System.Linq.AsyncEnumerable | 4 | 10,8% | Binary Incompatible |
| M:System.TimeSpan.FromSeconds(System.Double) | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbDataReader.GetOrdinal(System.String) | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbDataReader.GetValues(System.Object[]) | 2 | 5,4% | Source Incompatible |
| P:System.Data.OleDb.OleDbDataReader.FieldCount | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbDataReader.Read | 2 | 5,4% | Source Incompatible |
| T:System.Data.OleDb.OleDbDataReader | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbCommand.ExecuteReader | 2 | 5,4% | Source Incompatible |
| T:System.Data.OleDb.OleDbCommand | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbCommand.#ctor(System.String,System.Data.OleDb.OleDbConnection) | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbConnection.Open | 2 | 5,4% | Source Incompatible |
| T:System.Data.OleDb.OleDbConnection | 2 | 5,4% | Source Incompatible |
| M:System.Data.OleDb.OleDbConnection.#ctor(System.String) | 2 | 5,4% | Source Incompatible |
| M:System.Text.Json.JsonSerializer.Deserialize(System.IO.Stream,System.Type,System.Text.Json.JsonSerializerOptions) | 1 | 2,7% | Behavioral Change |

## Projects Relationship Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
    P2["<b>📦&nbsp;MdbCreateJson.csproj</b><br/><small>net8.0</small>"]
    P3["<b>📦&nbsp;JsonModel.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
    P4["<b>📦&nbsp;MdbReaderTests.csproj</b><br/><small>net8.0;net6.0</small>"]
    P5["<b>📦&nbsp;WindowsTests_x64.csproj</b><br/><small>net8.0-windows</small>"]
    P6["<b>📦&nbsp;WindowsTests_x86.csproj</b><br/><small>net8.0-windows</small>"]
    P2 --> P3
    P2 --> P1
    P3 --> P1
    P4 --> P3
    P4 --> P1
    P5 --> P1
    P6 --> P1
    click P1 "#srcmdbreadermdbreadercsproj"
    click P2 "#samplesmdbcreatejsonmdbcreatejsoncsproj"
    click P3 "#srcjsonmodeljsonmodelcsproj"
    click P4 "#testsmdbreadertestsmdbreadertestscsproj"
    click P5 "#testsmdbwindowsteststests_x64windowstests_x64csproj"
    click P6 "#testsmdbwindowsteststests_x86windowstests_x86csproj"

```

## Project Details

<a id="samplesmdbcreatejsonmdbcreatejsoncsproj"></a>
### samples\MdbCreateJson\MdbCreateJson.csproj

#### Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 2
- **Dependants**: 0
- **Number of Files**: 1
- **Number of Files with Incidents**: 1
- **Lines of Code**: 102
- **Estimated LOC to modify**: 0+ (at least 0,0% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["MdbCreateJson.csproj"]
        MAIN["<b>📦&nbsp;MdbCreateJson.csproj</b><br/><small>net8.0</small>"]
        click MAIN "#samplesmdbcreatejsonmdbcreatejsoncsproj"
    end
    subgraph downstream["Dependencies (2"]
        P3["<b>📦&nbsp;JsonModel.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        P1["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click P3 "#srcjsonmodeljsonmodelcsproj"
        click P1 "#srcmdbreadermdbreadercsproj"
    end
    MAIN --> P3
    MAIN --> P1

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 145 |  |
| ***Total APIs Analyzed*** | ***145*** |  |

<a id="srcjsonmodeljsonmodelcsproj"></a>
### src\JsonModel\JsonModel.csproj

#### Project Info

- **Current Target Framework:** net8.0;net7.0;net6.0;netstandard2.1
- **Proposed Target Framework:** net8.0;net7.0;net6.0;netstandard2.1;net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 2
- **Number of Files**: 4
- **Number of Files with Incidents**: 1
- **Lines of Code**: 94
- **Estimated LOC to modify**: 0+ (at least 0,0% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (2)"]
        P2["<b>📦&nbsp;MdbCreateJson.csproj</b><br/><small>net8.0</small>"]
        P4["<b>📦&nbsp;MdbReaderTests.csproj</b><br/><small>net8.0;net6.0</small>"]
        click P2 "#samplesmdbcreatejsonmdbcreatejsoncsproj"
        click P4 "#testsmdbreadertestsmdbreadertestscsproj"
    end
    subgraph current["JsonModel.csproj"]
        MAIN["<b>📦&nbsp;JsonModel.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click MAIN "#srcjsonmodeljsonmodelcsproj"
    end
    subgraph downstream["Dependencies (1"]
        P1["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click P1 "#srcmdbreadermdbreadercsproj"
    end
    P2 --> MAIN
    P4 --> MAIN
    MAIN --> P1

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 1231 |  |
| ***Total APIs Analyzed*** | ***1231*** |  |

<a id="srcmdbreadermdbreadercsproj"></a>
### src\MdbReader\MdbReader.csproj

#### Project Info

- **Current Target Framework:** net8.0;net7.0;net6.0;netstandard2.1
- **Proposed Target Framework:** net8.0;net7.0;net6.0;netstandard2.1;net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 0
- **Dependants**: 5
- **Number of Files**: 59
- **Number of Files with Incidents**: 2
- **Lines of Code**: 6214
- **Estimated LOC to modify**: 3+ (at least 0,0% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (5)"]
        P2["<b>📦&nbsp;MdbCreateJson.csproj</b><br/><small>net8.0</small>"]
        P3["<b>📦&nbsp;JsonModel.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        P4["<b>📦&nbsp;MdbReaderTests.csproj</b><br/><small>net8.0;net6.0</small>"]
        P5["<b>📦&nbsp;WindowsTests_x64.csproj</b><br/><small>net8.0-windows</small>"]
        P6["<b>📦&nbsp;WindowsTests_x86.csproj</b><br/><small>net8.0-windows</small>"]
        click P2 "#samplesmdbcreatejsonmdbcreatejsoncsproj"
        click P3 "#srcjsonmodeljsonmodelcsproj"
        click P4 "#testsmdbreadertestsmdbreadertestscsproj"
        click P5 "#testsmdbwindowsteststests_x64windowstests_x64csproj"
        click P6 "#testsmdbwindowsteststests_x86windowstests_x86csproj"
    end
    subgraph current["MdbReader.csproj"]
        MAIN["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click MAIN "#srcmdbreadermdbreadercsproj"
    end
    P2 --> MAIN
    P3 --> MAIN
    P4 --> MAIN
    P5 --> MAIN
    P6 --> MAIN

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 3 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 8250 |  |
| ***Total APIs Analyzed*** | ***8253*** |  |

<a id="testsmdbreadertestsmdbreadertestscsproj"></a>
### tests\MdbReaderTests\MdbReaderTests.csproj

#### Project Info

- **Current Target Framework:** net8.0;net6.0
- **Proposed Target Framework:** net8.0;net6.0;net10.0
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 2
- **Dependants**: 0
- **Number of Files**: 7
- **Number of Files with Incidents**: 2
- **Lines of Code**: 501
- **Estimated LOC to modify**: 4+ (at least 0,8% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["MdbReaderTests.csproj"]
        MAIN["<b>📦&nbsp;MdbReaderTests.csproj</b><br/><small>net8.0;net6.0</small>"]
        click MAIN "#testsmdbreadertestsmdbreadertestscsproj"
    end
    subgraph downstream["Dependencies (2"]
        P3["<b>📦&nbsp;JsonModel.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        P1["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click P3 "#srcjsonmodeljsonmodelcsproj"
        click P1 "#srcmdbreadermdbreadercsproj"
    end
    MAIN --> P3
    MAIN --> P1

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 1 | High - Require code changes |
| 🟡 Source Incompatible | 2 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 1 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 863 |  |
| ***Total APIs Analyzed*** | ***867*** |  |

<a id="testsmdbwindowsteststests_x64windowstests_x64csproj"></a>
### tests\MdbWindowsTests\tests_x64\WindowsTests_x64.csproj

#### Project Info

- **Current Target Framework:** net8.0-windows
- **Proposed Target Framework:** net10.0--windows
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 1
- **Dependants**: 0
- **Number of Files**: 5
- **Number of Files with Incidents**: 2
- **Lines of Code**: 155
- **Estimated LOC to modify**: 15+ (at least 9,7% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["WindowsTests_x64.csproj"]
        MAIN["<b>📦&nbsp;WindowsTests_x64.csproj</b><br/><small>net8.0-windows</small>"]
        click MAIN "#testsmdbwindowsteststests_x64windowstests_x64csproj"
    end
    subgraph downstream["Dependencies (1"]
        P1["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click P1 "#srcmdbreadermdbreadercsproj"
    end
    MAIN --> P1

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 15 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 424 |  |
| ***Total APIs Analyzed*** | ***439*** |  |

<a id="testsmdbwindowsteststests_x86windowstests_x86csproj"></a>
### tests\MdbWindowsTests\tests_x86\WindowsTests_x86.csproj

#### Project Info

- **Current Target Framework:** net8.0-windows
- **Proposed Target Framework:** net10.0--windows
- **SDK-style**: True
- **Project Kind:** DotNetCoreApp
- **Dependencies**: 1
- **Dependants**: 0
- **Number of Files**: 5
- **Number of Files with Incidents**: 2
- **Lines of Code**: 155
- **Estimated LOC to modify**: 15+ (at least 9,7% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["WindowsTests_x86.csproj"]
        MAIN["<b>📦&nbsp;WindowsTests_x86.csproj</b><br/><small>net8.0-windows</small>"]
        click MAIN "#testsmdbwindowsteststests_x86windowstests_x86csproj"
    end
    subgraph downstream["Dependencies (1"]
        P1["<b>📦&nbsp;MdbReader.csproj</b><br/><small>net8.0;net7.0;net6.0;netstandard2.1</small>"]
        click P1 "#srcmdbreadermdbreadercsproj"
    end
    MAIN --> P1

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 15 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 424 |  |
| ***Total APIs Analyzed*** | ***439*** |  |

