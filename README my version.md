# Mach-O-Static-Analysis-Lab
## Overview
### Introduction

Mach-O, short for Mach Object, is the native executable and object-file format used across Apple's operating-system ecosystem, including macOS, iOS, and other Apple platforms.

When conducting malware analysis or digital forensics, understanding the file format helps an analyst identify the binary's architecture, executable type, memory organization, dependencies, and embedded metadata.

Mach-O analysis is useful when investigating suspicious macOS applications, command-line binaries, libraries, downloaded files, and artifacts collected during incident response.

### Executable Format Comparison

Different operating systems commonly use different executable formats.

| Operating System | Common Executable Format |
|---|---|
| Windows | PE (Portable Executable) |
| Linux | ELF (Executable and Linkable Format) |
| macOS | Mach-O (Mach Object) |

An analyst should use tools capable of understanding the specific format rather than assuming that a parser designed for PE or ELF can inspect Mach-O files.

### Mach-O Structure

A Mach-O binary contains several structural components.

#### 1. Mach-O Header

The header identifies fundamental characteristics of the binary.

It includes fields such as:

- Magic value
- CPU type
- CPU subtype
- File type
- Number of load commands
- Size of load commands
- Header flags

The header helps determine what kind of binary is being analyzed and how the operating system may interpret it.

#### 2. Load Commands

Load commands provide instructions and metadata used by the operating system loader.

Examples include commands describing:

- Segment mappings
- Dynamic libraries
- Entry-point information
- UUID metadata
- Code-signature information
- Build-version information

Load commands provide structural information about the executable. Their presence alone does not prove that a particular operation occurred during execution.

#### 3. Segments

Segments describe groups of data mapped into a process's virtual memory.

Common segments include:

| Segment | General Purpose |
|---|---|
| `__TEXT` | Executable code and read-only data |
| `__DATA` | Data used by the program |
| `__LINKEDIT` | Linking-related information |

The exact segments and permissions depend on the binary and its build characteristics.

#### 4. Sections

Sections organize content within segments.

Examples include:

| Section | General Purpose |
|---|---|
| `__text` | Executable instructions |
| `__data` | Initialized writable data |
| `__bss` | Zero-initialized data |
| `__const` | Constant data |
| `__cstring` | C-style string data |

Section names and characteristics may differ between binaries.

### Mach-O Magic Values

Magic values help identify binary formats and byte order.

| Magic Value | Meaning |
|---|---|
| `FE ED FA CE` | 32-bit Mach-O |
| `FE ED FA CF` | 64-bit Mach-O |
| `CE FA ED FE` | Byte-swapped 32-bit Mach-O |
| `CF FA ED FE` | Byte-swapped 64-bit Mach-O |
| `CA FE BA BE` | Fat/Universal Binary container |
| `CA FE BA BF` | 64-bit Fat/Universal Binary container |

The observed byte representation must be interpreted with consideration of the format's byte order and whether the file is a thin binary or a Universal container.

### Thin and Universal Binaries

A thin Mach-O binary contains an image for a particular architecture.

A Universal or Fat Binary is a container that can hold multiple architecture-specific Mach-O images, allowing one distributed binary to support multiple CPU architectures.

Universal Binary slice identification and detailed architecture comparison are separate analytical tasks and should not be confused with examining the Mach-O format of an individual image.

### Static Analysis

Static analysis examines a file without executing it.

For Mach-O analysis, an analyst may examine:

- File identification
- Architecture
- Magic bytes
- Header fields
- Load commands
- Segments and sections
- Library dependencies
- Embedded strings
- Symbol information
- Code-signature metadata

Static analysis can provide useful investigative context, but it does not always establish the binary's actual runtime behavior.

### Tool Compatibility

Mach-O files require compatible inspection utilities.

Tools designed primarily for PE or ELF analysis may not recognize Mach-O binaries. In a Linux environment, the analyst may need LLVM utilities or another compatible parser.

Tool failures must be documented accurately. An unsupported file format does not mean that the file is corrupted or malicious.

### DFIR Relevance

Mach-O analysis can help an analyst:

- Identify macOS artifacts collected during an incident.
- Understand executable architecture and file type.
- Examine application structure and dependencies.
- Extract investigative leads from embedded strings.
- Assess the availability of signature-related metadata.
- Document analysis limitations.
- Preserve evidence and maintain reproducibility.

### Analytical Limitations

The presence of a string, library reference, section, symbol, or signature-related load command is not proof that the associated functionality was executed.

A signature-related metadata command does not independently establish signature validity or publisher trust.

The analyst should distinguish confirmed observations, interpretations, assumptions, and unknowns.

### Conclusion

Understanding Mach-O structure provides a foundation for static analysis of macOS executables.

A reliable investigation combines safe sample handling, format-aware tools, integrity verification, structural analysis, careful interpretation, and transparent documentation of limitations.


This lab investigates the Mach-O (Mach Object) executable format used by macOS and other Apple operating systems.

The analysis is performed in Ubuntu running under WSL. The lab focuses on static examination of a macOS executable without executing it.

The investigation covers sample acquisition, file identification, integrity verification, hexadecimal inspection, string analysis, Mach-O structural analysis, tool compatibility, and evidence documentation.

## Lab Objectives 

### Primary Objectives

- Acquire a macOS executable from a legitimate software release source and preserve its acquisition context.
- Inspect archive contents before extracting the executable.
- Establish file identity and integrity using file metadata and SHA-256 hashing.
- Maintain separation between the acquired artifact and the working copy.
- Examine hexadecimal data to identify binary-format signatures.
- Identify the major structural components of Mach-O executables.
- Investigate the purpose of headers, load commands, segments, and sections.
- Extract embedded strings and assess them as potential investigative leads.
- Identify library dependencies, symbol information, and signature metadata where supported by available tools.
- Assess the limitations of Linux-based binary inspection tools.
- Validate a compatible Mach-O parser before relying on its output.
- Maintain an evidence-based investigation record without executing the sample.

### Practical Skills

By completing this lab, the analyst should be able to:

- Recognize Mach-O as a macOS executable format.
- Differentiate format identification from detailed structural parsing.
- Understand the role of Mach-O magic values.
- Explain the purpose of architecture information, load commands, segments, and sections.
- Perform basic static analysis from a Linux environment.
- Document tool errors and analysis limitations.
- Avoid unsupported conclusions about maliciousness, execution, or publisher trust.
- Produce reproducible investigation notes and evidence records.

### Validation Criteria

The lab is considered complete when the analyst has:

- Successfully acquired and extracted the sample.
- Documented file identity and SHA-256.
- Verified original and working-copy integrity.
- Examined the binary's magic bytes.
- Collected static string-analysis output.
- Used a validated Mach-O-compatible parser to inspect structural metadata, or documented the parser limitations if structural analysis remains unavailable.
- Recorded actual observations and unknowns.
- Completed the investigation report without inventing findings or assigning an unsupported malware verdict.

## Lab Scenario

### Scenario

During a security investigation, an analyst receives a macOS executable for preliminary examination. The artifact was collected for review after being identified during a software-related investigation. Its origin is documented as a publicly available software release, but its file structure and characteristics have not yet been independently examined.

The analyst is working from an Ubuntu WSL environment and must perform the initial investigation without executing the file. The objective is to establish the artifact's identity, preserve its integrity, and understand its internal structure using static-analysis techniques.

### Investigation Task

The analyst must acquire and inspect the sample, identify its file format and architecture, calculate its SHA-256 hash, and examine its hexadecimal signature and embedded strings.

The investigation should also examine Mach-O structural metadata, including headers, load commands, segments, sections, dependencies, and signature-related information where compatible tools are available.

During the initial analysis, the analyst discovers that the installed Linux tools cannot parse the sample using the attempted commands. This limitation must be documented, and a compatible parser should be validated before structural conclusions are made.

### Expected Outcome

The investigation should produce a documented static-analysis record containing sample acquisition details, integrity information, observed file characteristics, tool compatibility findings, structural-analysis results where available, and outstanding evidence gaps.

The final assessment must distinguish directly observed evidence from interpretations and unknowns. The analyst must not infer malicious activity from file format, architecture, strings, dependencies, or metadata alone.

## Lab Environment

| Component | Details |
|---|---|
| Operating system | Ubuntu 24.04 WSL |
| Analysis platform | Linux command line |
| Sample | macli macOS binary |
| Archive | macli-darwin-universal.tar.xz |
| Analysis type | Static analysis |
| Primary tools | file, xxd, strings, grep, sha256sum, GNU objdump |
| Additional parser | LLVM tools, subject to installation and validation |
| Execution policy | Sample is not executed |

## Sample Source

Official project release:

https://github.com/ljh-sh/macli/releases

The sample was acquired from the project's macOS release archive.

Archive:

`macli-darwin-universal.tar.xz`

Extracted path:

`sample-intake/extracted/bin/macli`

## Lab Directory Structure

```text
lab35/
├── sample-intake/
│   ├── macli-darwin-universal.tar.xz
│   └── extracted/
│       └── bin/
│           └── macli
├── samples-original/
│   └── macli
├── working-copy/
│   └── macli
├── analysis/
├── evidence/
├── reports/
└── logs/
```

## Investigation Workflow

### 1. Sample Acquisition

- Download the archive from the official project release.
- Inspect the archive contents before extraction.
- Extract the sample into a dedicated directory.
- Identify the extracted file.

### 2. Initial Identification

Use `file` to identify the sample format and architecture.

Record the file size and calculate the SHA-256 hash.

### 3. Evidence Preservation

Preserve an original copy and create a separate working copy.

Compare hashes to confirm that both copies are identical.

### 4. Magic-Byte Analysis

Use `xxd` to examine the beginning of the binary.

Identify the observed magic bytes and compare them with Mach-O format signatures.

### 5. String Analysis

Use `strings` to extract readable strings.

Review potential URLs, configuration references, API-related strings, error messages, command references, and other investigation leads.

### 6. Tool Compatibility Assessment

Assess the availability and compatibility of Mach-O inspection tools.

Initial testing identified the following limitations:

- `otool` was not installed.
- `llvm-objdump` was not initially available.
- GNU `objdump` 2.42 did not recognize the sample.

These limitations were recorded in:

`logs/lab35-tool-assessment.txt`

### 7. Mach-O Structural Analysis

After validating a compatible parser, examine:

- Mach-O header
- CPU architecture and subtype
- File type
- Load commands
- Segments
- Sections
- Dynamic library references
- Symbols
- Code-signature metadata

### 8. Evidence and Reporting

Record observed output, hashes, tool versions, parser limitations, and investigation findings.

Distinguish confirmed observations from interpretations and unknowns.

## Current Progress

| Step | Activity | Status |
|---|---|---|
| 03 | Sample acquisition and extraction | Completed |
| 04 | Initial file identification | Pending documented output |
| 05 | Original and working-copy verification | Copies exist; hash verification pending documentation |
| 06 | Magic-byte examination | Pending |
| 07 | String analysis | Pending |
| 08 | Tool assessment | Completed |
| 09 | LLVM installation and validation | Pending |
| 10 | Format and architecture confirmation | Pending |
| 11 | Mach-O header analysis | Pending |
| 12 | Load-command analysis | Pending |
| 13 | Segment and section analysis | Pending |
| 14 | Library dependency analysis | Pending |
| 15 | String investigation | Pending |
| 16 | Symbols and signature metadata | Pending |
| 17 | Final report | Pending |

## Tool Limitation Finding

The initial Linux analysis environment did not include `otool` or `llvm-objdump`.

GNU `objdump` 2.42 was available but returned:

```text
objdump: working-copy/macli: file format not recognized
```

This demonstrated that the installed GNU Binutils build could not parse the sample using the attempted commands.

A compatible Mach-O parser is required for deeper structural analysis.

## Evidence Handling Principles

- Do not execute the sample.
- Preserve the original acquired artifact.
- Perform analysis on a working copy.
- Record hashes before and after analysis.
- Document tools and versions.
- Do not treat strings or metadata as proof of malicious activity.
- Document unavailable tools and unsupported features.
- Separate evidence, interpretation, and assumptions.

