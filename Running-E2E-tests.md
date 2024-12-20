## Prepare a host
Note that E2E tests require `ubuntu-jammy` and `almalinux-9` images to run. So, either use `Prog::Vm::HostNexus.assemble(..., default_boot_images: ["ubuntu-jammy", "almalinux-9], ...)"`, or download them after preparing the host:

```
> vmh.download_boot_image("almalinux-9", version: Config.almalinux_9_version)
> vmh.download_boot_image("ubuntu-jammy", version: Config.ubuntu_jammy_version)
```

## Run VmGroup tests

Start the VmGroup tests using:

```
> st = Prog::Test::VmGroup.assemble(test_reboot: false)
```

This will create some VMs, and then will run some commands inside them to verify they're functioning as expected, and then will destroy them.

You can monitor its progress using `[st.reload].map { |x| [x.prog, x.label] }`.

Eventually the strand will pop, so `st.reload` will cause `Sequel::NoExistingObject: Record not found`, and tests have finished at that point.