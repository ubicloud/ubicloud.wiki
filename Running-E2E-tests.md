## Prepare a host
Note that E2E tests require `ubuntu-jammy` and `almalinux-9` images to run. So, either use `Prog::Vm::HostNexus.assemble(..., default_boot_images: ["ubuntu-jammy", "almalinux-9], ...)"`, or download them after preparing the host:

```
> vmh.download_boot_image("almalinux-9", version: Config.almalinux_9_version)
> vmh.download_boot_image("ubuntu-jammy", version: Config.ubuntu_jammy_version)
```

