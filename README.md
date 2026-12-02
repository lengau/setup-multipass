# Setup Multipass

A GitHub Action to install and configure [Canonical Multipass](https://multipass.run/) on GitHub-hosted and self-hosted runners.

## Supported Platforms

* **Linux** (`snap install multipass`)
* **macOS** (`brew install --cask multipass`)
* **Windows** (`multipass.msi`)

## Usage

```yaml
steps:
  - uses: lengau/setup-multipass@v1
    id: multipass
    with:
      wait: true
  - run: |
      echo "Installed Multipass ${{ steps.multipass.outputs.version }}"
      multipass version
```

## Inputs

| Name | Description | Required | Default |
| --- | --- | --- | --- |
| `wait` | Wait for Multipass to complete install and startup | `false` | `'true'` |
| `driver` | Multipass virtualization driver to configure (e.g., `qemu`, `lxd`, `hyperv`) | `false` | `''` |
| `update-remotes` | Update Multipass image remotes after startup | `false` | `'true'` |

## Outputs

| Name | Description |
| --- | --- |
| `version` | Installed Multipass version |

## Runner Caveats

* **Nested virtualization:** Launching Multipass VMs in CI requires hardware/nested virtualization support on the runner:
  * **Linux:** `x86_64` GitHub-hosted runners (`ubuntu-22.04`, `ubuntu-24.04`, `ubuntu-26.04`) expose `/dev/kvm`. Standard GitHub-hosted ARM runners (`ubuntu-24.04-arm`, `ubuntu-26.04-arm`) do not expose `/dev/kvm`.
  * **macOS:** Intel runners (`macos-15-intel`, `macos-26-intel`) are supported (QEMU runs without nested `Hypervisor.framework`, so VM boot takes longer). Apple Silicon GitHub-hosted runners (`macos-14`, `macos-15`, `macos-latest`) do not expose the CPU virtualization features required by the Multipass installer.
  * **Windows:** `windows-2025` (`windows-latest`) is supported. `windows-2022` is not supported with Multipass `1.17.2` because Windows Server 2022 truncates Hyper-V virtual adapter names to 27 characters (`vEthernet (Multipass vNetw)`), causing `multipassd` startup to fail.
* **macOS `sudo` wrapper:** On macOS, the action configures `multipass` to run via `sudo` as a workaround for [canonical/multipass#4588](https://github.com/canonical/multipass/issues/4588).

## License

See [LICENSE](LICENSE).
