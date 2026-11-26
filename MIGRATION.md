# Migration Guide: Linux-Only to Cross-Platform Actions

This guide helps you migrate from the original Linux-only Autonomi actions to the new cross-platform actions that support Windows, macOS, and Linux.

## Quick Migration

### Before (Linux-only)
```yaml
- name: Start Autonomi Network
  uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1
  with:
    autonomi-version: 'stable-2025.7.1.3'
    node-count: '25'
    enable-evm: 'true'

- name: Cleanup Autonomi Network
  if: always()
  uses: maidsafe/autonomi-actions/cleanup-autonomi-network@v1
  with:
    upload-logs: 'true'
```

### After (Cross-platform)
```yaml
- name: Start Autonomi Network
  uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1  # Same usage!
  with:
    autonomi-version: 'stable-2025.7.1.3'
    node-count: '25'
    enable-evm: 'true'

- name: Cleanup Autonomi Network
  if: always()
  uses: maidsafe/autonomi-actions/cleanup-autonomi-network@v1  # Same usage!
  with:
    upload-logs: 'true'
```

**The good news:** The interface is identical! The actions automatically detect the platform and handle everything accordingly.

## Adding Cross-Platform Support

### 1. Update Your Matrix Strategy

**Before:**
```yaml
jobs:
  test:
    runs-on: ubuntu-latest  # Linux only
```

**After:**
```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
```

### 2. Update Binary References in Scripts

**Before:**
```yaml
- name: Run tests
  run: |
    ./target/release/ant --local file upload test.txt
```

**After:**
```yaml
- name: Run tests
  shell: bash  # Ensure bash on all platforms
  run: |
    # Platform-specific binary handling
    if [[ "${{ runner.os }}" == "Windows" ]]; then
      ANT_BIN="./target/release/ant.exe"
    else
      ANT_BIN="./target/release/ant"
    fi

    $ANT_BIN --local file upload test.txt
```

### 3. Handle Platform-Specific Tools

**Before:**
```yaml
- name: Parse output
  run: |
    ADDRESS=$(rg "At address: ([0-9a-f]+)" -o -r '$1' ./upload_output)
```

**After:**
```yaml
- name: Parse output
  shell: bash
  run: |
    # Use ripgrep if available, fallback to grep
    if command -v rg &> /dev/null; then
      ADDRESS=$(rg "At address: ([0-9a-f]+)" -o -r '$1' ./upload_output)
    else
      ADDRESS=$(grep -oE "At address: ([0-9a-f]+)" ./upload_output | grep -oE "[0-9a-f]+$")
    fi
```

## Complete Migration Example

Here's how to migrate the existing `ant-cli-tests.yml` workflow:

### Before (Linux + separate Windows job)
```yaml
name: ANT CLI Tests

jobs:
  cli-tests:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        include:
          - os: ubuntu-latest
          - os: macos-latest

  cli-tests-windows:
    runs-on: windows-latest
    # Separate job with different script logic
```

### After (Unified cross-platform job)
```yaml
name: ANT CLI Tests

jobs:
  cli-tests:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        include:
          - os: ubuntu-latest
          - os: macos-latest
          - os: windows-latest  # All in one job!

    steps:
      # Same steps for all platforms with conditional logic
```

## Platform-Specific Considerations

### Windows
- Always use `shell: bash` for consistency
- Binary names include `.exe` extension
- PowerShell available for JSON parsing if `jq` not available
- Process management uses `tasklist`/`taskkill`

### macOS
- ARM64 (M1) and x86_64 runners available
- Uses Homebrew for package installation
- Same Unix-like behavior as Linux

### Linux
- Same behavior as before
- Uses `apt-get` for package installation
- Uses standard Unix tools

## Breaking Changes

The new actions have **no breaking changes** in terms of inputs/outputs. However:

1. **Binary caching keys** now include platform and architecture
2. **Log artifact names** include platform information
3. **Error messages** may differ slightly due to platform detection

## Rollback Strategy

If you need to rollback to Linux-only functionality:

```yaml
- uses: maidsafe/autonomi-actions/spawn-autonomi-network/legacy_action@v1
- uses: maidsafe/autonomi-actions/cleanup-autonomi-network/legacy_action@v1
```

## Testing Your Migration

1. **Start with a single platform** to verify basic functionality
2. **Add gradual platform support** (e.g., Ubuntu → macOS → Windows)
3. **Test with smaller node counts** initially to reduce resource usage
4. **Enable log uploads** during migration for debugging

### Recommended Testing Sequence

```yaml
# Phase 1: Test cross-platform action on Linux only
strategy:
  matrix:
    os: [ubuntu-latest]

# Phase 2: Add macOS
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest]

# Phase 3: Add Windows
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest, windows-latest]
```

## Performance Considerations

### Node Count Recommendations
- **Linux**: 25 nodes (same as before)
- **macOS**: 20-25 nodes (similar performance)
- **Windows**: 15-20 nodes (may be slower to start)

### Timeout Adjustments
Consider increasing timeouts for Windows:

```yaml
timeout-minutes: ${{ matrix.os == 'windows-latest' && 90 || 60 }}
```

## Common Migration Issues

### 1. Path Separators
**Problem:** Hard-coded forward slashes in paths
**Solution:** Use `${{ runner.os }}` conditions or bash consistently

### 2. Missing Tools
**Problem:** Platform doesn't have `ripgrep`, `jq`, etc.
**Solution:** Add fallback logic or let the action handle prerequisites

### 3. Binary Extensions
**Problem:** Forgetting `.exe` extension on Windows
**Solution:** Use conditional binary naming as shown above

### 4. Process Management
**Problem:** Using `pkill` on Windows
**Solution:** Let the cleanup action handle platform-specific process management

## Support and Troubleshooting

If you encounter issues during migration:

1. **Enable verbose logging**: Set `ANT_LOG: "v"`
2. **Upload logs**: Use `upload-logs: 'true'` in cleanup
3. **Check platform detection**: Review the action logs for platform/architecture detection
4. **Compare with working examples**: Reference the example workflows in this repository

## Benefits After Migration

✅ **Broader testing coverage** across all major platforms
✅ **Consistent behavior** regardless of platform
✅ **Single workflow** instead of platform-specific jobs
✅ **Automatic platform detection** and handling
✅ **Better error messages** with platform context
✅ **Future-proof** for new platforms and architectures