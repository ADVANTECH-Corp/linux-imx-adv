# linux-imx-adv

Linux kernel for Advantech i.MX boards. This repository is the base
for new Advantech development on top of the NXP i.MX kernel.

## Branches

| Branch | Description |
|---|---|
| `lf-6.18.y` | NXP `lf-6.18.y`, imported unchanged (default branch) |
| `adv_<version>` | Advantech BSP branch created from the current NXP `lf-6.18.y` commit |
| `main` | This README only |

## Origin

| Item | Value |
|---|---|
| Upstream | https://github.com/nxp-imx/linux-imx |
| Released BSP sources | https://github.com/ADVANTECH-Corp/linux-imx |
| Base branch | `lf-6.18.y` |

## Release branch SOP

Create every Advantech branch from the current NXP `lf-6.18.y` branch.
The branch naming convention is `adv_<version>`.
Release tags use the NXP BSP format
`lf-<kernel-version>-<bsp-version>`; for example, `lf-6.18.20-2.0.0`.

Example: create `adv_6.18.20_2.0.0`.

```bash
cd linux-imx

git remote add adv https://github.com/ADVANTECH-Corp/linux-imx-adv.git

git fetch origin lf-6.18.y

git branch adv_6.18.20_2.0.0 origin/lf-6.18.y

git push --set-upstream adv adv_6.18.20_2.0.0

git tag -a lf-6.18.20-2.0.0 -m "Advantech 6.18.20-2.0.0"

git push adv refs/tags/lf-6.18.20-2.0.0
```

## Contributing

Commit messages follow the seven rules of a good commit message and
carry a `Signed-off-by` line. One commit covers one function.

## License

GPL-2.0, as for the Linux kernel. See `COPYING` on the `lf-6.18.y` branch.
