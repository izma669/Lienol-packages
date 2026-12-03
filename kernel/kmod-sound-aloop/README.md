# kmod-sound-aloop

OpenWrt feed package for the ALSA loopback kernel module (`snd-aloop`),
used by CamillaDSP to bridge players to the real sound card.

## Layout

```
kernel/kmod-sound-aloop/
├── Makefile
└── README.md
```

## Required kernel config

A clean build needs the kernel symbol enabled, for example in
`target/linux/generic/config-4.14`:

```
CONFIG_SND_ALOOP=m
```

If the symbol is left as `# CONFIG_SND_ALOOP is not set`, the package will
build but stay empty (no `snd-aloop.ko`).

## Build

```sh
./scripts/feeds update -i packages
./scripts/feeds install -p packages kmod-sound-aloop
make package/feeds/packages/kmod-sound-aloop/compile V=s
```

Result:

```
bin/targets/<target>/packages/kmod-sound-aloop_<ver>_<arch>.ipk
/usr/lib/modules/<kernel>/snd-aloop.ko
```

After install, `modprobe snd-aloop` creates:

```
card 1: Loopback [Loopback]
```

## Runtime chain

```
player -> hw:Loopback,0,0
CamillaDSP: hw:Loopback,1,0 -> DSP -> hw:audio,0
```
