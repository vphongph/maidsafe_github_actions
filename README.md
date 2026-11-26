# Autonomi GitHub Actions

Reusable GitHub Actions for testing and managing Autonomi networks. These actions provide an easy way to spin up local Autonomi testnets with EVM support for CI/CD pipelines across **Windows**, **macOS**, and **Linux** platforms.

## Actions

### 🚀 spawn-autonomi-network

Starts a local Autonomi testnet with optional EVM support. This action handles all prerequisites, downloads binaries, and configures the network automatically across all supported platforms.

**Features:**
- **Cross-platform support** (Windows, macOS, Linux)
- **Multi-architecture support** (x86_64, ARM64)
- Downloads and caches platform-specific Autonomi binaries
- Builds EVM testnet from source if needed
- Configurable node count and network settings
- Automatic peer discovery and network verification
- Support for custom rewards addresses
- Automatically extracts and sets SECRET_KEY for ant CLI operations
- Platform-specific binary naming and path handling

**Usage:**
```yaml
- name: Start Autonomi Network
  uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1
  with:
    autonomi-version: 'stable-2025.7.1.3'
    node-count: '25'
    enable-evm: 'true'
    rewards-address: '0x03B770D9cD32077cC0bF330c13C114a87643B124'
```

**Inputs:**
| Input | Description | Default | Required |
|-------|-------------|---------|----------|
| `autonomi-version` | Autonomi version to use | `stable-2025.7.1.3` | No |
| `node-count` | Number of nodes to start | `25` | No |
| `rewards-address` | EVM address for rewards | `0x03B770D9cD32077cC0bF330c13C114a87643B124` | No |
| `enable-evm` | Start EVM testnet alongside network | `true` | No |
| `wait-for-network` | Time to wait for network start (seconds) | `15` | No |

**Outputs:**
| Output | Description |
|--------|-------------|
| `peer-address` | First peer address from the started network |
| `network-status` | Status of the network startup (`running`/`failed`) |

### 🧹 cleanup-autonomi-network

Stops Autonomi network processes and cleans up resources across all platforms. Always use this action to ensure proper cleanup of network resources.

**Features:**
- **Cross-platform process management** (Windows, macOS, Linux)
- Graceful network shutdown with platform-specific commands
- Process cleanup with fallback mechanisms
- Optional log collection and upload
- Configurable directory preservation
- Comprehensive cleanup verification
- Platform-specific binary detection and termination

**Usage:**
```yaml
- name: Cleanup Autonomi Network
  if: always()
  uses: maidsafe/autonomi-actions/cleanup-autonomi-network@v1
  with:
    upload-logs: 'true'
    keep-directories: 'true'
```

**Inputs:**
| Input | Description | Default | Required |
|-------|-------------|---------|----------|
| `upload-logs` | Upload logs as artifacts | `false` | No |
| `keep-directories` | Keep network directories after cleanup | `true` | No |
| `timeout-minutes` | Maximum cleanup time | `5` | No |

**Outputs:**
| Output | Description |
|--------|-------------|
| `cleanup-status` | Status of cleanup (`success`/`partial`) |

## Complete Example

Here's a complete workflow that demonstrates both actions across multiple platforms:

```yaml
name: Test with Autonomi Network

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test-with-autonomi:
    runs-on: ${{ matrix.os }}
    timeout-minutes: 60
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Start Autonomi Network
        uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1
        with:
          autonomi-version: 'stable-2025.7.1.3'
          node-count: '25'
          enable-evm: 'true'
      
      - name: Run your tests
        shell: bash
        run: |
          # Your test commands here using ant CLI
          # Use --local flag to connect to the local network automatically

          # Platform-specific binary handling
          if [[ "${{ runner.os }}" == "Windows" ]]; then
            ANT_BIN="ant.exe"
          else
            ANT_BIN="ant"
          fi

          # Example: Upload a file
          echo "Test data" > test.txt
          $ANT_BIN --local file upload test.txt --public

          # The network peer address is also available as: ${{ steps.start-network.outputs.peer-address }}
          echo "Network is running, peer: ${{ steps.start-network.outputs.peer-address }}"
          
      - name: Cleanup Autonomi Network
        if: always()
        uses: maidsafe/autonomi-actions/cleanup-autonomi-network@v1
        with:
          upload-logs: 'true'
          keep-directories: 'false'
```

## Environment Variables

The actions set up several environment variables that your tests can use:

- `ANT_PEERS`: The peer address of the first node in the network
- `SECRET_KEY`: The deployer secret key for ant CLI payment operations (when EVM is enabled)
- `EVM_NETWORK`: Set to `local` when EVM is enabled
- `ANT_LOG`: Set to `v` for verbose logging

**Note:** When using the ant CLI with these actions, you can use the `--local` flag which automatically connects to the local network setup.

## Requirements

- **OS**: Windows, macOS, or Linux (latest GitHub runner versions recommended)
- **Runner**: These actions install system dependencies and may require `sudo` access on Unix-like systems
- **Rust**: The spawn action installs the Rust toolchain automatically
- **Foundry**: Installed automatically when EVM support is enabled
- **Architecture**: Supports x86_64 and ARM64 (platform availability depends on GitHub runner support)

## Advanced Usage

### Custom Binary Versions

```yaml
- uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1
  with:
    autonomi-version: 'stable-2025.7.2.0'  # Use a specific version
    node-count: '50'                        # Larger network
```

### Minimal Network (No EVM)

```yaml
- uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1
  with:
    enable-evm: 'false'
    node-count: '10'
```

### Debug with Log Upload

```yaml
- uses: maidsafe/autonomi-actions/cleanup-autonomi-network@v1
  if: always()
  with:
    upload-logs: 'true'
    keep-directories: 'true'  # Preserve for debugging
```

### Platform-Specific Configuration

The actions automatically detect the platform and architecture, but you can also use conditional configuration:

```yaml
- name: Configure platform-specific settings
  run: |
    if [[ "${{ runner.os }}" == "Windows" ]]; then
      echo "NODE_COUNT=15" >> $GITHUB_ENV  # Smaller network for Windows
    else
      echo "NODE_COUNT=25" >> $GITHUB_ENV
    fi

- uses: maidsafe/autonomi-actions/spawn-autonomi-network@v1
  with:
    node-count: ${{ env.NODE_COUNT }}
```

### Using Legacy Actions

If you need the original Linux-only functionality, you can still use the legacy actions:

```yaml
- uses: maidsafe/autonomi-actions/spawn-autonomi-network/legacy_action@v1
- uses: maidsafe/autonomi-actions/cleanup-autonomi-network/legacy_action@v1
```

## Troubleshooting

### Network Startup Issues

1. Check the action logs for specific error messages
2. Verify the Autonomi version exists in the releases
3. Ensure sufficient resources (CPU/memory) for the node count

### Cleanup Issues

1. The cleanup action reports `partial` status when some processes couldn't be stopped gracefully
2. Enable log upload to diagnose issues: `upload-logs: 'true'`
3. Check artifact uploads for detailed cleanup logs

### Binary Download Failures

1. Verify the `autonomi-version` parameter matches a valid GitHub release
2. Check network connectivity in the runner environment
3. The action supports both `stable-X.X.X` and `X.X.X` version formats
4. Ensure the requested version has binaries available for your platform and architecture
5. Check the GitHub releases page for available binary variants

### Platform-Specific Issues

**Windows:**
- Ensure PowerShell execution policies allow script execution
- Some antivirus software may flag the binaries - whitelist if necessary
- Network startup may be slower than on Unix-like systems

**macOS:**
- ARM64 runners (M1) may have different performance characteristics
- Ensure Homebrew is available for dependency installation
- Gatekeeper may require binary verification for unsigned binaries

**Linux:**
- Different distributions may have varying package availability
- Ensure sufficient permissions for `/usr/local/bin` installation
- Container environments may require additional configuration

## Contributing

This repository contains reusable GitHub Actions for the Autonomi ecosystem. When contributing:

1. Test changes thoroughly with different configurations
2. Update documentation for any new features or parameters
3. Follow semantic versioning for releases
4. Ensure backward compatibility when possible

## License

These actions are provided under the same license as the Autonomi project.