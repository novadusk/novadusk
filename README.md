I work on embedded Linux and system virtualization. My sensor driver fixes are in `linux-next`.

- **IIO / ADXL345** — [Separate read errors from event state](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=b801674ff0b06834b3d55f5cb2a93e62865b5948) · [Cache the event period only after a successful write](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=c24a4cfbfadbbf3f46d76ee58debf6b040f78768)
- **Media / IMX415** — [Keep exposure steady when changing the frame rate](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=3db8e37b966b35e60db6b7ae215cbbce4ec70b43)

On Rockchip platforms, I’ve also contributed fixes for [HDMI hotplug](https://github.com/armbian/linux-rockchip/pull/582), [camera initialization](https://github.com/rockchip-linux/mpp/commit/20959ec3dabb313b8c33ca0b7b09c06ffd2a9caa) and [HEVC ROI buffer bounds](https://github.com/rockchip-linux/mpp/commit/dd1ce3d9e7e83c2a8c64d10a896b810e195335aa).
