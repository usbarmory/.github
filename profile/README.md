# USB armory GitHub organization

This GitHub organization was initially created to support the [USB
armory](https://github.com/usbarmory/usbarmory/wiki).

It later expanded to additional projects, platforms and architectures thanks to
the growth of the [TamaGo](https://github.com/usbarmory/tamago) framework for
bare metal Go.

# Maintainers

  * [Andrea Barisani](https://github.com/abarisani)
  * [Daniele Bianco](https://github.com/danbia)
  * [Andrej Rosano](https://github.com/andrejro)

# Map

```
┌────────────┐ ┌─ MK I ──┐  ┌─ crucible   ┌─ mxc-scc2      boot-transparency ─┐
│ USB ARMORY ├─┐         ├──┘             ┌─ mxs-dcp       ┌──────── go-boot ─┘
└────────────┘ └─ MK II ─┘  └─ interlock ─┴─ caam-keyblob  ┌──────── eggshell
                    │                                      │ ┌────── kotama
 Armory Boot  ──────┘             ┌────────┐    ┌─ amd64 ──┘ │
 Armory Drive ──────┘ ─── arm ────┤ TAMAGO ├────┼─ arm64     │
 Armored Witness ───┘     ─┬─     └────────┘    └─ riscv64 ──┘
                           │                       ───┬───
                           └─────── GoTEE ────────────┘
```

# Contact

`usbarmory@inversepath.com`
