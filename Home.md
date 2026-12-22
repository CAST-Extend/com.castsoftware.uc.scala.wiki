# DISCLAIMER
The extension is delivered as-is and the extension is published under GNU LGPL v3 open source license.

# 1. Description

The Extension should be used in the following situation: your application contains **Scala** (`.scala`) source code and you want CAST Imaging / CAST AIP to discover Scala objects (packages, classes, traits, objects, methods, fields, etc.), the links between them, and to flag violations of Scala-specific coding best practices.

The Extension is a Universal Analyzer (UA) based Field Extension, and it is intended to extend the technology coverage of CAST AIP for the following technology:

**Scala** (including Scala 2 and Scala 3 syntax: `given`/`using`, `enum`, `extension`, `opaque type`, `export`, etc.)

The Extension adds extra artifacts (28 object types) and extra quality rules (35 rules).

## 1.1 Version

The table below indicates the current version of the Extension and history of versions.

- Version: 1.0.0 (not published)
- Date: 15/09/2026
- Key Notes: First release. UA-based Scala parser producing 28 object types and 35 quality rules (reliability, security, performance, maintainability).

- Version: 1.0.1 (not published)
- Date: 01/10/2026
- Key Notes: Installation debug, links to tables.

- Version: 1.0.2
- Date: 21/12/2026
- Key Notes: Version for Extend (removed).

- Version: 1.2.0
- Date: 22/12/2026
- Key Notes: Install bug.

## 1.2 Use Cases

The Extension is covering the following use cases:

Extension of quality rules
- Technology: Scala
- Quality: Reliability, Security, Performance, Maintainability (35 rules, see [5.3 Quality Rules](#53-quality-rules))

Extension of artifacts:
- Types: Packages, Imports, Classes (Abstract/Sealed/Case), Objects (Case/Package), Traits (Sealed), Enums, Extensions, Constructors, Methods, `val`/`var`/`lazy val`, Type Aliases, Exports, Annotations, Function literals, local `val`/`var` (see [5.1 Outputs](#51-outputs))

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented:

| CAST AIP Release | has previously worked | in version of extension |
|:-----------------------:|:------------------------------:|:-----------------------------:|
| 8.3.x and above | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 1.0.0 |
| 8.0.x to 8.2.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 1.0.0 |
| Below 8.0.x | Not supported | None |

Dependencies declared in the package manifest (`plugin.nuspec`):
- `CAIP` >= 8.0.0
- `com.castsoftware.internal.platform` >= 0.0.5

## 2.2 Other Technology Compatibility
No additional information is available.

# 3. Prerequisites & Installation

## 3.1 Prerequisites

The following table gives the complete list of technical prerequisites to be met before installing the Extension:
* An installation of any compatible release of CAST AIP (see table above)
* Powershell 7.x or above must be installed and set in the global PATH (`pwsh.exe`)
* Python 3.9+ runtime, as provided/embedded by the CAST AIP Universal Analyzer

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader, or select it in AIPConsole
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager or AIPConsole
  * Installing an extension with new CAST Schemas in Server Manager:
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas in Server Manager:
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application. Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

WARNING: All files should be coded in UTF-8, otherwise the extension could fail in detecting violations.

# 4. How to Use

## 4.1 Features and Environment
* If your application contains Scala source code and you want to view Scala object types and their links with other objects, use this extension
* This Extension will analyze `.scala` files, extract architectural objects, dependencies, and quality-rule violations
* You can create a user defined universal analyzer job, or simply let CAST AIP auto-detect `.scala`/`.SCALA` files declared in the extension metamodel (category `SCALA`, attribute `extensions = *.scala;*.SCALA`)

## 4.2 Analysis Strategy
The Extension operates through the standard two-phase CAST Universal Analyzer / Application Extension lifecycle:

1. **UA level (`language_quality_checker.py` / analyser)** — during the reverse-engineering (KB scan) phase, it scans every processed source file for `package` declarations and writes package/parenthood candidates to an intermediate exchange file (`SCALA.cast.ua.analyser.intermediate_file.json`).
2. **Application level, object creation phase (`end_application_create_objects`)** — reads the extension configuration file (`<application_name>_configuration.json`) to override debug/verbose flags, version, and language fingerprint, then parses all selected source files with `SCALA_ArchitectureParser` (via `language_parser.LanguageParser`) to build the full object/dependency model.
3. **Application level, end of analysis (`end_application`)** — runs additional content enrichment (updates CAST system views), creates all custom links between detected objects, and runs `SCALA_QualityChecker` to detect quality-rule violations, attaching them to the corresponding metrics.

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

### Packaging and delivering source code of specific technology
The whole Scala project (sbt/Maven/Gradle project layout) has to be provided for the analysis. The project has to contain at least the following types of file:

| Source type | Required Extension |
| ------------- | ----------------- |
| Scala source files | `*.scala`, `*.SCALA` |

### Configure analysis
Include the folder(s) containing `.scala` files in a standard Analysis Unit; no additional custom Analysis Unit configuration is required, as file detection is driven by the `SCALA` category `extensions` attribute declared in the metamodel.

### Analyzing source code
Proceed as usual (Discover Packages / Add source code / Run Analysis in AIP Console, or standard CAST Console workflow).

### Configuring TCC
No specific TCC calibration is required by this Extension; it does not define entry points/end points for Transaction Configuration Center. Standard Scala classes, methods, and objects created by the Extension can be used like any other CAST object when defining custom Transaction Configuration.

## 4.4 Documentation History
No additional information is available.

# 5. What Results Can be Expected
Once the analysis/snapshot generation has completed, the following objects, links and violations will be available in CAST Enlighten/TCC.

## 5.1 Outputs
The Extension produces new artifacts by parsing `.scala` source files. The table below lists all 28 object types created (see `artifacts.csv`), with their hierarchy depth (1 = top level, up to 4 = nested/local elements):

| Language Artifact | CAST Object Type | Depth |
|---|---|:---:|
| Package | SCALAPackage | 1 |
| Import | SCALAImport | 2 |
| Class | SCALAClass | 2 |
| AbstractClass | SCALAAbstractClass | 2 |
| SealedClass | SCALASealedClass | 2 |
| CaseClass | SCALACaseClass | 2 |
| Object | SCALAObject | 2 |
| CaseObject | SCALACaseObject | 2 |
| PackageObject | SCALAPackageObject | 2 |
| Trait | SCALATrait | 2 |
| SealedTrait | SCALASealedTrait | 2 |
| Enum | SCALAEnum | 2 |
| Extension | SCALAExtension | 2 |
| Constructor | SCALAConstructor | 3 |
| AuxiliaryConstructor | SCALAAuxiliaryConstructor | 3 |
| Method | SCALAMethod | 3 |
| AbstractMethod | SCALAAbstractMethod | 3 |
| ImplicitDef | SCALAImplicitDef | 3 |
| GivenInstance | SCALAGivenInstance | 3 |
| Val | SCALAVal | 3 |
| Var | SCALAVar | 3 |
| LazyVal | SCALALazyVal | 3 |
| TypeAlias | SCALATypeAlias | 3 |
| OpaqueTypeAlias | SCALAOpaqueTypeAlias | 3 |
| Export | SCALAExport | 3 |
| Annotation | SCALAAnnotation | 4 |
| FunctionLiteral | SCALAFunctionLiteral | 4 |
| LocalVal | SCALALocalVal | 4 |
| LocalVar | SCALALocalVar | 4 |

## 5.2 Links
The Extension creates the following kinds of dependency, as detected by `SCALA_ArchitectureParser.py`:

| Dependency expression | Description |
|---|---|
| `contains` | Parent-child structural containment (e.g. package contains class, class contains method) |
| `package` | File declares this package |
| `import X` | Import usage |
| `export X` | Scala 3 `export` clause |
| `extends X` | Class/trait inheritance (`extends` / `with`) |
| `new X` | Constructor instantiation |
| `<qualified.call>` | Qualified method/field call |

Additionally, at UA level, `sourceFile` objects are linked to their `SCALAPackage` parent object based on detected `package` declarations.

## 5.3 Quality Rules
The Extension implements 35 quality rules, covering the *reliability*, *maintainability*, *security* and *performance* categories, each mapped to a CAST Rule ID (Health/AIP rulebook) and, where applicable, referencing standard CWE weaknesses. For a detailed list of all implemented quality rules, please refer to `metrics.csv`, included in the extension package.

| Code | Name | Category | Severity | CAST Rule ID |
|---|---|---|:---:|:---:|
| SC-001 | AvoidUsingNullValues | reliability, maintainability | high | 2582452 |
| SC-002 | AvoidMutableVariables | maintainability | medium | 2582454 |
| SC-003 | AvoidUnsafeTypeCasting | reliability | high | 2582456 |
| SC-004 | AvoidCatchingBroadExceptions | reliability | high | 2582458 |
| SC-005 | AvoidReturnStatement | maintainability | low | 2582460 |
| SC-006 | AvoidMutableCollections | maintainability | medium | 2582462 |
| SC-007 | AvoidThreadSleep | performance, reliability | medium | 2582464 |
| SC-008 | AvoidDeprecatedApiUsage | maintainability | medium | 2582466 |
| SC-009 | AvoidIsInstanceOfChecks | reliability | medium | 2582468 |
| SC-010 | AvoidEmptyCatchBlocks | reliability | high | 2582470 |
| SC-011 | AvoidWildcardImports | maintainability | low | 2582472 |
| SC-012 | AvoidSystemExitCalls | reliability | high | 2582474 |
| SC-013 | AvoidRuntimeExec | security | high | 2582476 |
| SC-014 | AvoidHardCodedCredentials | security | high | 2582478 |
| SC-015 | AvoidInfiniteLoops | reliability | high | 2582480 |
| SC-016 | AvoidIncorrectSynchronized | reliability | medium | 2582482 |
| SC-017 | AvoidPrintlnInProduction | maintainability | low | 2582484 |
| SC-018 | AvoidMethodsWithTooManyParameters | maintainability | medium | 2582486 |
| SC-019 | AvoidOverridingFinalize | reliability | medium | 2582488 |
| SC-020 | AvoidFutureWithoutFailureHandling | reliability | medium | 2582490 |
| SC-021 | AvoidSqlInjectionStringInterpolation | security | high | 2582492 |
| SC-022 | AvoidXmlExternalEntityProcessing | security | high | 2582494 |
| SC-023 | AvoidDeserializationOfUntrustedData | security | high | 2582496 |
| SC-024 | AvoidDivisionWithoutZeroCheck | reliability | medium | 2582498 |
| SC-025 | AvoidDeadCodeAfterReturn | maintainability | low | 2582500 |
| SC-026 | AvoidExcessivelyLongMethods | maintainability | medium | 2582502 |
| SC-027 | AvoidCircularPackageDependencies | maintainability | medium | 2582504 |
| SC-028 | AvoidMultipleConcreteInheritance | maintainability | medium | 2582506 |
| SC-029 | AvoidMatchWithoutDefaultCase | reliability | medium | 2582508 |
| SC-030 | AvoidHardCodedIpAddresses | security, maintainability | medium | 2582510 |
| SC-031 | AvoidUsingAnyType | reliability, maintainability | medium | 2582512 |
| SC-032 | AvoidUncheckedAnnotations | reliability | medium | 2582514 |
| SC-033 | AvoidThrowWithoutDeclaredType | maintainability | low | 2582516 |
| SC-034 | AvoidBlockingCallsInFuture | performance, reliability | high | 2582518 |
| SC-035 | AvoidHardCodedTimeouts | maintainability | low | 2582520 |

Rules tagged *security* map to standard CWE weaknesses, e.g.: CWE-78 (OS Command Injection, SC-013), CWE-89 (SQL Injection, SC-021), CWE-611 (XXE, SC-022), CWE-502 (Insecure Deserialization, SC-023), CWE-369 (Divide by Zero, SC-024), CWE-561 (Dead Code, SC-025), CWE-478 (Missing Default Case, SC-029).

Additionally, a standard **Cyclomatic Complexity** metric is computed for Scala code (`if`, `for`, `case`, `while` constructs), as defined in `SCALACastMetrics.xml`.

# 7. Components Present in the Package
Analysis is accomplished both through standard language definition files:
- `SCALACastMetrics.xml` (Cyclomatic Complexity metric definition)
- `SCALALanguagePattern.xml` (string/comment delimiters used by CAST core parsing)
- `SCALAMetaModel.xml` (object/link/category metamodel, `SCALA` technology category, file number 582)

together with a Python part, taking care of both object/link extraction and quality rule detection:
- `analyser.py` / `language_quality_checker.py` — UA-level extension (`SCALA_analyser`): scans files for package declarations during the KB scan
- `application_extension.py` — Application-level extension (`ExtensionApplication`): orchestrates object creation, link creation, and metrics/violations computation
- `application_parser_wrapper.py` — Maps parser-extracted objects/rules to CAST types and creates them in the KB
- `language_parser.py` — Loads `artifacts.csv` mapping and drives `SCALA_ArchitectureParser`
- `SCALA_ArchitectureParser.py` — Core Scala source parser: extracts 28 object types and dependency links (`contains`, `package`, `import`, `export`, `extends`, `new`, qualified calls)
- `SCALA_QualityChecker.py` — Detects violations for the 35 quality rules listed in `metrics.csv`
- `scala_parser_utils.py` — Shared utilities: literal/comment masking, offset-to-line/column conversion, source snippet extraction
- `generic_parsing_utility.py` — Generic buffer/comment-stripping utilities used across the language parser
- `content_enrichment.py` — Post-analysis KB enrichment (system views update, custom object import from the UA intermediate file)
- `utility.py` — Shared logging, configuration file reading, CSV I/O and misc helper utilities
- `artifacts.csv` — Mapping of parser artifact types to CAST object types and hierarchy depth
- `metrics.csv` — Definition of the 35 quality rules (code, name, category, severity, description, CAST Rule ID)
- `APPNAME_configuration.json` — Per-application configuration file template (debug/verbose flags, extension version/date, language fingerprint)
- `InstallScripts/` — CAST Storage Service DIAG schema install/uninstall scripts, and Common ADG/DIAG/assessment-model configuration for custom metrics and quality rule trees

# 8. Version of Documentation Used

Version 2.1 of "Extension - Template description page" is used for this document.

