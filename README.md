# linux-imx-adv

Linux kernel for Advantech i.MX boards. This repository is the base
for new Advantech development on top of the NXP i.MX kernel.

## Branches

| Branch | Description |
|---|---|
| `lf-6.18.y` | NXP `lf-6.18.y`, imported unchanged (default branch) |
| `adv_<version>` | Advantech BSP branch created from the `SRCREV` pinned by its BSP recipe |
| `main` | This README only |

## Origin

| Item | Value |
|---|---|
| Upstream | https://github.com/nxp-imx/linux-imx |
| Released BSP sources | https://github.com/ADVANTECH-Corp/linux-imx |
| Source branch | `lf-6.18.y` |
| Release base | `SRCREV` in the matching `meta-imx-bsp` Linux recipe |

## Release branch SOP

Create every Advantech branch from the `SRCREV` pinned by the matching
`meta-imx-bsp` Linux recipe. `SRCBRANCH` identifies the source branch;
it must not be used as the release base because its tip can be newer than
the BSP source revision. The branch naming convention is `adv_<version>`.
Release tags use the NXP BSP format
`lf-<kernel-version>-<bsp-version>`; for example, `lf-6.18.20-2.0.0`.
Each release tag must point to that recipe's `SRCREV`.

Example: create `adv_6.18.20_2.0.0`.

```bash
cd linux-imx

git remote add adv https://github.com/ADVANTECH-Corp/linux-imx-adv.git

# Obtain SRCREV from meta-imx-bsp/recipes-kernel/linux/linux-imx_*.bb.
# Example for the 6.18.20 BSP:
SRCREV=b096ce610e956cc2596006343df8a2a26ed6e019

git fetch origin "$SRCREV"

git branch adv_6.18.20_2.0.0 "$SRCREV"

git push --set-upstream adv adv_6.18.20_2.0.0

git tag -a lf-6.18.20-2.0.0 "$SRCREV" \
  -m "Linux 6.18.20 BSP release"

git push adv refs/tags/lf-6.18.20-2.0.0
```

## Contributing

Commit messages follow the seven rules of a good commit message and
carry a `Signed-off-by` line. One commit covers one function.

## License

GPL-2.0, as for the Linux kernel. See `COPYING` on the `lf-6.18.y` branch.
