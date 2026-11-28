# Investigation Notes — Lab 35: Mach-O File Format Analysis

## Investigation Overview

The objective of this investigation is to examine a macOS Mach-O executable using static-analysis techniques within Ubuntu WSL.

The sample was acquired from an official project release. The investigation does not involve executing the binary.

The initial analysis focused on sample acquisition, extraction, analysis workspace availability, and the compatibility of installed inspection tools.

## Sample Information

| Field | Value |
|---|---|
| Sample name | macli |
| Archive | macli-darwin-universal.tar.xz |
| Source | https://github.com/ljh-sh/macli/releases |
| Archive format | XZ-compressed TAR |
| Extracted path | sample-intake/extracted/bin/macli |
| Analysis copy | working-copy/macli |
| Analysis platform | Ubuntu WSL |
| Analysis type | Static |
| Execution | Not performed |

## Acquisition Observations

The downloaded archive was present in the sample-intake directory.

Archive listing was performed before extraction:

```bash
tar -tJf macli-darwin-universal.tar.xz
```

Observed contents:

```text
bin/
bin/macli
```

The archive was extracted successfully:

```bash
mkdir -p extracted
tar -xJf macli-darwin-universal.tar.xz -C extracted
```

The extracted file was located using:

```bash
find extracted -type f
```

Observed output:

```text
extracted/bin/macli
```

## Initial Workspace

The sample was available in the working-copy directory.

```text
working-copy/macli
```

The existence of the working copy was confirmed indirectly by the subsequent GNU objdump testing commands targeting this path.

The hash comparison between the original and working copy should be documented after verification.

## Tool Assessment

The following commands were used to assess Mach-O parser availability.

### otool

```bash
command -v otool
```

No executable path was returned.

Attempted inspection:

```bash
otool -h working-copy/macli
```

Observed:

```text
Command 'otool' not found
```

### llvm-objdump

```bash
command -v llvm-objdump
```

No executable path was returned.

Versioned LLVM binaries were also checked:

```bash
ls /usr/bin/llvm-* 2>/dev/null | grep -E 'objdump|readobj|otool'
```

No matching tool was identified.

### GNU objdump

Installed version:

```text
GNU objdump (GNU Binutils for Ubuntu) 2.42
```

Header inspection attempt:

```bash
objdump -f working-copy/macli
```

Observed:

```text
objdump: working-copy/macli: file format not recognized
```

Section inspection attempt:

```bash
objdump -h working-copy/macli
```

Observed:

```text
objdump: working-copy/macli: file format not recognized
```

## Tool Assessment Log

The initial tool assessment was recorded in:

```text
logs/lab35-tool-assessment.txt
```

The log contains:

- Date and time of assessment
- otool availability
- llvm-objdump availability
- GNU objdump version
- Header-inspection result
- Section-inspection result

## Confirmed Findings

1. The archive was downloaded into the sample-intake directory.
2. Archive contents were inspected before extraction.
3. The archive contained `bin/macli`.
4. The archive was extracted successfully.
5. The extracted executable was located.
6. GNU objdump 2.42 was installed.
7. `otool` was unavailable.
8. `llvm-objdump` was not initially available.
9. GNU objdump failed to recognize the sample using the attempted commands.
10. Tool limitations were documented.

## Pending Analysis

The following items remain pending direct observation and verification:

- File-format confirmation using `file`
- Architecture confirmation
- File size documentation
- SHA-256 hash
- Original and working-copy hash comparison
- Mach-O magic-byte identification
- Header-field analysis
- Load-command analysis
- Segment and section analysis
- Library dependency analysis
- String extraction and investigation
- Symbol analysis
- Code-signature metadata
- Compatible parser installation and validation
- Final report

## Evidence Versus Interpretation

### Evidence

The archive listing, extracted-file listing, tool availability checks, and GNU objdump error messages are directly observed outputs.

### Interpretation

The initial analysis environment lacks a suitable Mach-O structural inspection tool. GNU objdump's failure indicates that the attempted inspection is unsupported by the installed build or tool configuration.

### Unknown

The binary's complete structural properties, architecture details, load commands, dependencies, symbols, and code-signature information have not yet been fully established in the documented investigation.

## Assessment

The acquisition and initial environment assessment were successful.

The investigation encountered a tooling limitation during Mach-O parsing. This limitation was documented instead of treating the unsupported format as a sample anomaly or making assumptions about the binary's contents.

Further static analysis requires a compatible Mach-O parser.
