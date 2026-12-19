<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="novadusk — Linux kernel, device drivers, system virtualization" src="./assets/header-light.svg" width="100%" />
</picture>

<br />

### Upstream

Patches applied to `linux-next` (`iio.git` and `media.git`).

- **drivers/iio/accel/adxl345**  
  Propagate `regmap` negative error codes instead of folding them into boolean event states, and update the event period cache only after a successful register write.  
  <sub>[`b801674ff0b0`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=b801674ff0b06834b3d55f5cb2a93e62865b5948) · [`c24a4cfbfadb`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=c24a4cfbfadbbf3f46d76ee58debf6b040f78768)</sub>

- **drivers/media/i2c/imx415**  
  Preserve exposure stability when vertical blanking (`VBLANK`) is updated dynamically.  
  <sub>[`3db8e37b966b`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=3db8e37b966b35e60db6b7ae215cbbce4ec70b43)</sub>
