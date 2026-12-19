<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="novadusk — Embedded software and Linux systems. From firmware to kernel observability." />
</p>

<p align="center">
  <b>Linux Kernel · BSP · Device Drivers · System Virtualization</b><br />
  C / C++ · Python · ARM64 · eBPF · QEMU / VirtIO-PCI
</p>

## Open Source Contributions

Focused on Linux kernel device drivers, error propagation, and hardware register consistency.

| Project | Contribution | Evidence |
| :--- | :--- | :--- |
| **Linux Kernel (IIO)** | Propagate ADXL345 `regmap` negative error codes cleanly and update event period cache only after successful register writes (534 UBSan checks). | [Event state](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=b801674ff0b06834b3d55f5cb2a93e62865b5948) · [Period cache](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=c24a4cfbfadbbf3f46d76ee58debf6b040f78768) |
| **Linux Kernel (Media)** | Fix IMX415 exposure jump when dynamically updating vertical blanking (`VBLANK`). | [linux-next commit](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=3db8e37b966b35e60db6b7ae215cbbce4ec70b43) |

## Technical Focus

| Domain | Stack |
| :--- | :--- |
| **Kernel & Drivers** | Linux scheduling / memory / IRQ · Device Tree · `regmap` · IIO · V4L2 / DMA-BUF · DRM/FB · PCIe BAR/MSI/DMA · SocketCAN |
| **Platform & Virtualization** | ARM64 boot & MMU/Cache · QEMU q35 / VirtIO-PCI · RK3576 / RK3588 (RGA / MPP / RKNN) · U-Boot · Buildroot · FreeRTOS |
| **Observability & Diagnostics** | eBPF / libbpf CO-RE · tracepoint · cgroup v2 · PSI · perf / bpftrace · ASan / UBSan |
| **Languages & Tooling** | C · C++ · Python · Shell · GCC / Clang · CMake · GDB · Git |
