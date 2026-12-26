# 88XXau Wi-Fi driver for Galaxy A6 2018 (LineageOS 24)

Prebuilt `88XXau.ko` and the GitHub Actions workflow that builds it. No PC needed.

## Tested on

- Phone: Samsung Galaxy A6 2018 (`a6lte`)
- ROM: `24.0-20261203-UNOFFICIAL-a6lte` (Android 17)
- Kernel: `3.18.140-SIMPLE-KERNEL_V1.0`
- Kali root terminal with a USB OTG Wi-Fi adapter

Other ROM builds or kernels may reject the module. Use it at your own risk: a kernel module can freeze or reboot your phone.

## Install

1. Download `88XXau.ko` from **Releases** into your Download folder.
2. In a root terminal, run:

```
insmod /sdcard/Download/88XXau.ko
ip link | grep wlan
```

A new `wlan` interface should appear. Run `insmod` again after every reboot.

## Build it yourself

1. Get your kernel config on the phone: `cp /proc/config.gz /sdcard/`
2. Fork this repo and replace `config.gz` with yours.
3. Open **Actions**, pick the build workflow and tap **Run workflow**.
4. Download the artifact when the run turns green.

If your ROM build is different, change the kernel source in the workflow to match it.

## Troubleshooting

- `No such file or directory`: check the path to the `.ko` file.
- `Invalid module format`: run `dmesg | tail`. If it mentions `module_layout`, the kernel source does not match your ROM.

## Credits and sources

- ROM and kernel: [ReQoRB/android_kernel_samsung_exynos7870](https://github.com/ReQoRB/android_kernel_samsung_exynos7870/tree/lineage-24.0) (`lineage-24.0`)
- Driver: [aircrack-ng/rtl8812au](https://github.com/aircrack-ng/rtl8812au/tree/v5.6.4.2) (`v5.6.4.2`), with small compatibility edits made by the workflow
- Compiler: LineageOS prebuilt GCC 4.9

The kernel and driver are GPL-licensed. Only test on networks you own or have permission to test.
