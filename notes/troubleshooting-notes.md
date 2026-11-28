# Troubleshooting Notes — Lab 35: Mach-O File Format Analysis

## 1. Archive Extraction Directory Missing

### Issue

Attempted to list extracted files:

```bash
find extracted -type f
```

Observed:

```text
find: ‘extracted’: No such file or directory
```

### Cause

The extraction directory had not yet been created or the extraction step had not been completed.

### Resolution

Created the extraction directory:

```bash
mkdir -p extracted
```

Extracted the archive:

```bash
tar -xJf macli-darwin-universal.tar.xz -C extracted
```

Verified the extracted file:

```bash
find extracted -type f
```

Observed:

```text
extracted/bin/macli
```

### Lesson

Verify that the extraction directory exists and extraction has completed before searching for files.

---

## 2. otool Not Available

### Issue

Attempted to inspect the Mach-O header:

```bash
otool -h working-copy/macli
```

Observed:

```text
Command 'otool' not found
```

### Cause

Apple's `otool` utility was not installed in the Ubuntu WSL environment.

### Resolution

Tool availability was documented.

A compatible Mach-O parser is required for equivalent structural inspection.

### Lesson

Do not assume that macOS analysis utilities are available on Linux.

---

## 3. llvm-objdump Not Found

### Issue

Checked for LLVM's object inspection tool:

```bash
command -v llvm-objdump
```

No executable path was returned.

Additional checks:

```bash
ls /usr/bin/llvm-* 2>/dev/null | grep -E 'objdump|readobj|otool'
```

No matching tool was identified.

### Cause

The required LLVM inspection utility was not initially installed or available in the executable search path.

### Resolution

LLVM installation and validation were planned as the next step.

The package availability should be verified before installation.

### Lesson

Check tool availability and version before relying on commands in a DFIR workflow.

---

## 4. GNU objdump Does Not Recognize the Sample

### Issue

Attempted file-header inspection:

```bash
objdump -f working-copy/macli
```

Observed:

```text
objdump: working-copy/macli: file format not recognized
```

Attempted section inspection:

```bash
objdump -h working-copy/macli
```

Observed:

```text
objdump: working-copy/macli: file format not recognized
```

### Cause

The installed GNU Binutils 2.42 build did not recognize the sample's format using the attempted inspection commands.

### Resolution

The limitation was recorded in:

```text
logs/lab35-tool-assessment.txt
```

A Mach-O-compatible parser will be validated before further structural analysis.

### Lesson

An unsupported file format does not mean that the sample is corrupted or malicious.

---

## 5. Avoid Assuming Structural Findings

### Issue

Mach-O-specific commands were initially planned before verifying tool support.

### Resolution

The workflow was revised to:

1. Assess available tools.
2. Record failures.
3. Identify a compatible parser.
4. Validate the parser against the sample.
5. Perform structural analysis only after parser compatibility is established.

### Lesson

Tool validation should precede conclusions about binary structure.

---

## 6. Analysis Limitations

The following items are not yet established:

- Complete architecture information
- Mach-O header fields
- Load commands
- Segment and section metadata
- Dynamic library references
- Symbols
- Code-signature validity

These must not be presented as findings until supporting evidence is collected.

## Final Troubleshooting Principle

Errors produced by analysis tools are useful evidence of environmental limitations.

Document the error, identify the limitation, and select a compatible tool. Do not convert tool failure into a malware indicator or invent a result.
