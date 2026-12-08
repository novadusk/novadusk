<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="novadusk — Embedded software and Linux systems. From firmware to kernel observability." />
</p>

<p align="center">
  <b>Embedded Software &amp; Linux Systems</b><br />
  FreeRTOS · Linux kernel observability · Industrial edge platforms
</p>

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 &nbsp; <a href="https://github.com/novadusk/MemScope-Guard">MemScope Guard ↗</a></h3>
      <p>Linux memory pressure and fragmentation diagnostics, with an emphasis on runtime evidence.</p>
      <p><code>Linux</code> <code>eBPF</code> <code>Python</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>02 &nbsp; <a href="https://github.com/novadusk/stm32-freertos-range-hood-controller">FreeRTOS Controller ↗</a></h3>
      <p>STM32F103 controller combining sensor acquisition, PID motor control, UART/DMA and IAP.</p>
      <p><code>STM32</code> <code>FreeRTOS</code> <code>C</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 &nbsp; <a href="https://github.com/novadusk/linux-physical-memory-fragmentation-detector">Memory Fragmentation ↗</a></h3>
      <p>eBPF tools for observing Linux physical memory fragmentation and buddy allocator behavior.</p>
      <p><code>Linux memory</code> <code>BCC</code> <code>Python</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>04 &nbsp; <a href="https://github.com/novadusk/mine-inspection-platform-mimo">Edge Inspection Platform ↗</a></h3>
      <p>Multi-modal inspection robotics bringing together edge perception, station dispatch and verification workflows.</p>
      <p><code>Edge perception</code> <code>Robotics</code> <code>C++</code></p>
    </td>
  </tr>
</table>

<sub>Project titles link to private source repositories. Sign in with an authorized account to access them.</sub>

## Engineering toolkit

| Focus | Technologies |
| :--- | :--- |
| **Firmware & control** | STM32 · ARM Cortex-M · FreeRTOS · PID · UART/DMA · IAP |
| **Linux & observability** | Linux kernel · Memory subsystem · eBPF · BCC / bpftrace |
| **Languages** | C · C++ · Python · Shell · ARM assembly |
| **Build & debug** | GCC / Clang · CMake · Make · GDB · OpenOCD · Git |

## Open source

| Project | Contribution | Evidence |
| :--- | :--- | :--- |
| **Linux IIO** | Propagate ADXL345 register errors and update the event period cache only after a successful write. | [Event state](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=b801674ff0b06834b3d55f5cb2a93e62865b5948) · [Period cache](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=c24a4cfbfadbbf3f46d76ee58debf6b040f78768) |
| **Linux Media** | Keep IMX415 exposure stable when vertical blanking changes. | [linux-next commit](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=3db8e37b966b35e60db6b7ae215cbbce4ec70b43) |
| **Linux Test Project** | Fix ARM32 time64 compatibility in the `_newselect` tests. | [LTP commit](https://github.com/linux-test-project/ltp/commit/e74f6d6f1c09e6be1aee0a09d347d818be3a36e8) |
| **Rockchip MPP** | Release camera resources on initialization failure and fix ROI buffer handling. | [Camera cleanup](https://github.com/rockchip-linux/mpp/commit/20959ec3dabb313b8c33ca0b7b09c06ffd2a9caa) · [ROI fix](https://github.com/rockchip-linux/mpp/commit/dd1ce3d9e7e83c2a8c64d10a896b810e195335aa) |
| **Armbian** | Guard the optional CEC adapter during DW-HDMI hotplug and support `.dtso` overlays. | [HDMI fix](https://github.com/armbian/linux-rockchip/pull/582) · [Overlay tooling](https://github.com/armbian/build/pull/10963) |
| **watchdogd** | Add optional memory pressure monitoring with Linux PSI. | [Upstream commit](https://github.com/troglobit/watchdogd/commit/1136801c99c47d5ece2b34e40e2c80ca1a500d4d) |
