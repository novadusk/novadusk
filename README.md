<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="novadusk — Embedded software and Linux systems. From firmware to kernel observability." />
</p>

<p align="center">
  <b>Linux Kernel · BSP · Device Drivers · System Virtualization</b><br />
  C / C++ · Python · ARM64 · eBPF · QEMU / VirtIO-PCI
</p>

## Open Source Contributions

Focused on Linux device drivers, syscall ABI compatibility, memory safety, and system observability.

| Project | Contribution | Evidence |
| :--- | :--- | :--- |
| **Linux Kernel (IIO)** | Propagate ADXL345 `regmap` negative error codes cleanly and update event period cache only after successful register writes (534 UBSan checks). | [Event state](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=b801674ff0b06834b3d55f5cb2a93e62865b5948) · [Period cache](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=c24a4cfbfadbbf3f46d76ee58debf6b040f78768) |
| **Linux Kernel (Media)** | Fix IMX415 exposure jump when dynamically updating vertical blanking (`VBLANK`). | [linux-next commit](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=3db8e37b966b35e60db6b7ae215cbbce4ec70b43) |
| **LTP** | Fix ARM32 / time64 `_newselect` ABI compatibility with `__kernel_old_timeval` layout conversion; cleared 6 failures on RK3576 `select02`. | [LTP commit](https://github.com/linux-test-project/ltp/commit/e74f6d6f1c09e6be1aee0a09d347d818be3a36e8) |
| **Rockchip MPP** | Unwind DMA-BUF fd and mapping resources on initialization failure; fix VEPU541 CTU confusion causing heap out-of-bounds write (ASan/UBSan verified). | [PR #975](https://github.com/rockchip-linux/mpp/pull/975) · [Commit 20959ec](https://github.com/rockchip-linux/mpp/commit/20959ec3dabb313b8c33ca0b7b09c06ffd2a9caa) · [Commit dd1ce3d9](https://github.com/rockchip-linux/mpp/commit/dd1ce3d9e7e83c2a8c64d10a896b810e195335aa) |
| **Armbian** | Guard optional CEC adapter with `cec_is_registered()` during DW-HDMI HPD hotplug; add `.dtso` support and exit code handling in `armbian-add-overlay`. | [PR #582](https://github.com/armbian/linux-rockchip/pull/582) · [PR #10963](https://github.com/armbian/build/pull/10963) |
| **watchdogd** | Add optional Linux PSI memory pressure monitoring (`some`/`full` multi-window alerts) with config validation and reload error propagation. | [PR #59](https://github.com/troglobit/watchdogd/pull/59) · [Commit 1136801](https://github.com/troglobit/watchdogd/commit/1136801c99c47d5ece2b34e40e2c80ca1a500d4d) |

## Technical Focus

| Domain | Stack |
| :--- | :--- |
| **Kernel & Drivers** | Linux scheduling / memory / IRQ · Device Tree · `regmap` · IIO · V4L2 / DMA-BUF · DRM/FB · PCIe BAR/MSI/DMA · SocketCAN |
| **Platform & Virtualization** | ARM64 boot & MMU/Cache · QEMU q35 / VirtIO-PCI · RK3576 / RK3588 (RGA / MPP / RKNN) · U-Boot · Buildroot · FreeRTOS |
| **Observability & Diagnostics** | eBPF / libbpf CO-RE · tracepoint · cgroup v2 · PSI · perf / bpftrace · ASan / UBSan |
| **Languages & Tooling** | C · C++ · Python · Shell · GCC / Clang · CMake · GDB · Git |
