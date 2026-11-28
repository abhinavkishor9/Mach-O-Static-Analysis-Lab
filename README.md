# Mach-O Static Analysis Lab

## Overview

This lab investigates the Mach-O (Mach Object) executable format used by macOS and other Apple operating systems.

The analysis is performed in Ubuntu running under WSL. The lab focuses on static examination of a macOS executable without executing it.

The investigation covers sample acquisition, file identification, integrity verification, hexadecimal inspection, string analysis, Mach-O structural analysis, tool compatibility, and evidence documentation.

## Objectives

- Acquire a macOS executable from a legitimate source.
- Inspect the downloaded archive before extraction.
- Identify the file format and architecture.
- Preserve the acquired artifact and create a working copy.
- Calculate and compare SHA-256 hashes.
- Examine Mach-O magic bytes and file headers.
- Extract and analyze strings.
- Investigate segments, sections, load commands, and dependencies.
- Identify available static-analysis tools and their limitations.
- Document observations, evidence gaps, and conclusions.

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

## Conclusion

This lab develops practical familiarity with Mach-O binaries and the challenges of examining macOS executables from a Linux analysis environment.

The investigation emphasizes safe sample handling, static analysis, parser validation, tool limitations, and evidence-based reporting.

The presence of a Mach-O executable, architecture metadata, library references, or embedded strings does not by itself establish malicious activity.
