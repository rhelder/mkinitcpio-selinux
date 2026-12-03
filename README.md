# SELinux Module for `mkinitcpio`

The `mkinitcpio` SELinux module makes `mkinitcpio` work with the [upstream
reference policy](https://github.com/SELinuxProject/refpolicy) when run by an
unconfined user or system administrator.

`mkinitcpio` cannot successfully generate the initramfs under the reference
policy, even when run in the unconfined domain, because when `mkinitcpio`
calls `depmod` or `kmod` there is a transition into the `kmod_t` domain, and
`kmod_t` does not have the necessary permissions to manage the files in
`mkinitcpio`'s build root (which, if `mkinitcpio` is run in the unconfined
domain, are labeled `user_tmp_t`).

This module solves the problem by introducing the following domains:
*   `mkinitcpio_t`: The domain in which `mkinitcpio` runs. This domain does
    not transition to `kmod_t`.
*   `mkinitcpio_exec_t`: The type of `/usr/bin/mkinitcpio`. When
    `/usr/bin/mkinitcpio` is executed by a user in the `unconfined_t` domain or
    `sysadm_t` domain, there is a transition into the `mkinitcpio_t` domain.
*   `mkinitcpio_tmp_t`: The type of any files created by processes in the
    `mkinitcpio_t` domain in `/tmp`. These are managed only by `mkinitcpio_t`.

The module confines `mkinitcpio` by granting `mkinitcpio` as few permissions
as possible to modify files outside of its build root (i.e., the ones labelled
`mkinitcpio_tmp_t`) and in the EFI partition. At the same time, the module
makes some compromises to support `mkinitcpio`'s intended functionality and to
work well with various user configurations. The module allows `mkinitcpio` to
read all non-security files (so `mkinitcpio` should be able to access files
specified in the `FILES` array in `mkinitcpio.conf`) and to execute all
executables (so `mkinitcpio` should be able to run `ldd` on binaries specified
in the `BINARIES` array in `mkinitcpio.conf`).

## Limitations

Technically, this module allows `mkinitcpio` to manage files in any DOS
filesystem. Because of the `genfscon` rules in the `filesystem` module of the
reference policy, the EFI partition, which must be a FAT filesystem, will be
dynamically assigned the type `dosfs_t`, even if file context rules dictate
that it should have the type `boot_t`. Maybe there's a way to ensure that the
EFI partition has the `boot_t` type (mount options don't seem to work for some
reason), but in the meantime, this module allows `mkinitcpio_t` to manage
`dosfs_t` files.

This module has not yet been extensively tested. Firstly, the module has only
been tested against the default `mkinitcpio` configuration, with the following
hooks:

```
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt filesystems fsck)
```

In preliminary testing, files added to `FILES` and binaries added to
`BINARIES` were successfully added to the initramfs.

Secondly, this module has only been tested using my setup, where I use
`mkinitcpio` to generate a UKI using `ukify`, which is subsequently signed by
`systemd-sbsign`. As a result, there is not a clear delineation of what
permissions are required by `mkinitcpio` alone, by `systemd-ukify` alone, or
by `systemd-sbsign` alone, and it cannot be guaranteed that this module will
allow `mkinitcpio` to function in different pipelines. Because it is
non-trivial to test alternative setups myself, the module is developed against
my setup for now. Reports and contributions from users with different setups
are welcome.
