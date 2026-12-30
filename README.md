# bios-cloud-lab

Gigabyte X870E AORUS MASTER X3D ICE · Ryzen 9 9950X3D · Debian 13

**SVM Mode (AMD-V)** is the only BIOS setting required for virtualization in [Project 1](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md). Linux KVM must also allow nesting so OpenStack inside `cloud01` can run `first-vm`.

## Check before rebooting

Run in Fish on the physical host as your regular user. These checks are read-only.

```fish
hostname
LC_ALL=C lscpu | grep -E '^(Model name|Virtualization|Thread\(s\) per core):'
ls -l /dev/kvm
cat /sys/module/kvm_amd/parameters/nested
echo 'IOMMU group count'
find /sys/kernel/iommu_groups -mindepth 1 -maxdepth 1 -type d | wc -l
```

- Expect `labonsky-lab`, `AMD-V`, a character device at `/dev/kvm` and `Y` or `1` for nesting. If all match, skip BIOS changes.
- If AMD-V is missing, check SVM Mode in the BIOS.
- If AMD-V appears but a file is missing, check the KVM driver and boot messages below. A missing file alone does not establish that SVM is disabled.
- `N` or `0` means nesting is disabled in the Linux `kvm_amd` module.

## Check the BIOS if needed

- Open the lab console. Press **Delete** during startup and enter **Advanced Mode**.
- Find **Tweaker → Advanced CPU Settings → SVM Enable**. Some firmware versions call it **SVM Mode**.
- Record the current value. If disabled, select **Enabled**, save and reboot. Repeat the checks above.
- To undo the change, restore the recorded value and reboot.

## After a firmware reset

- Keep both onboard LAN ports enabled for the [active-backup bond](https://github.com/labonsky/network-fixes-cloud-lab). Verify both links before relying on remote access.
- On 29 December 2026, `sudo dmidecode -t memory` reported **6,000 MT/s** configured on all four 64 GB modules. Check the configured speed when comparing [DeepSeek results](https://labonsky.com/local-ai/benchmarks/deepseek). KVM does not require that speed.

## Leave other settings unchanged

- **IOMMU** matters for future PCIe passthrough. A positive group count shows Linux exposes IOMMU groups. Zero groups do not block Project 1.
- **SMT** normally gives two threads per core on this CPU. It is optional for KVM.
- **Above 4G Decoding**, **Re-Size BAR**, **SR-IOV** and **Secure Boot** need no changes for this deployment.

## Diagnose missing KVM support

```fish
lsmod | grep -E '^kvm'
sudo journalctl -k -b --no-pager | grep -iE 'kvm|svm|amd-vi|iommu'
```

Look for an explicit firmware warning such as `SVM disabled by BIOS`. Keep raw logs out of Git.

[Gigabyte AMD 800 BIOS guide](https://download.gigabyte.com/FileList/Manual/mb_manual_amd800-bios_e_20260512.pdf?v=8602cabd7843ff02e0a533776d1292ed#page=10) · [Linux nested KVM guide](https://docs.kernel.org/virt/kvm/x86/running-nested-guests.html)
