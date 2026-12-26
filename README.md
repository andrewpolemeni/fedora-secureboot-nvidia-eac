# Fedora KDE: NVIDIA, Secure Boot, and Fortnite

Steps to use a UBlue-signed NVIDIA driver with Secure Boot enabled, then
remove the local akmods signing key so Fortnite's Easy Anti-Cheat (EAC) does
not encounter an unrecognized MOK.

> Keep the local akmods key enrolled until the UBlue NVIDIA driver is loaded
> and verified after reboot. Do not disable Secure Boot.

These steps are for package-based Fedora KDE (DNF), not Fedora Atomic or
other rpm-ostree/bootc systems. Use UBlue packages that match your Fedora
release, GPU, and exact running kernel; example versions below are from one
Fedora 45 installation and will age.

## Why a local akmods key exists

When NVIDIA is installed as an akmod on a Secure Boot system, akmods builds
the kernel module locally and signs it with a locally generated certificate.
Enrolling that certificate as a MOK lets Secure Boot's kernel trust the
locally signed module. A certificate name such as `fedora_<number>_<suffix>`
is a generated identity, not proof that Fedora issued it. Fedora's
[MOK documentation](https://docs.fedoraproject.org/en-US/quick-docs/mok-enrollment/)
describes this self-signing flow and recommends deleting the key when it is
no longer needed.

## 1. Install the matching UBlue NVIDIA packages

Check the kernel and Secure Boot state:

```bash
uname -r
mokutil --sb-state
```

Choose the official UBlue NVIDIA image for the Fedora release and kernel.
Verify its signature, kernel metadata, and signing certificate using UBlue's
current instructions. Confirm the certificate is the UBlue key already
enrolled on the machine. An akmods certificate whose name contains `fedora`
is a locally generated key, not the official Fedora Secure Boot CA.

Use UBlue's [akmods NVIDIA artifacts](https://github.com/ublue-os/akmods) for
the Fedora release and kernel. The `ublue-os-nvidia-addons` package supplies
repository configuration; by default, those repositories are disabled. The
upstream [`nvidia-install.sh`](https://github.com/ublue-os/akmods/blob/main/build_files/nvidia/nvidia-install.sh)
shows how UBlue assembles its NVIDIA package set.

For package-based Fedora KDE, install the matching add-ons package, then
replace the current NVIDIA kernel module with the UBlue-signed kmod built for
the exact running kernel. The old and replacement kmod packages can own
identical paths, so swap them in the same DNF transaction. Next, remove
`akmod-nvidia` without autoremove:

```bash
sudo dnf5 remove --no-autoremove akmod-nvidia
```

Finally, replace the RPM Fusion NVIDIA userspace packages with the matching
UBlue/Negativo17 userspace set in a reviewed DNF transaction. Enable the
UBlue NVIDIA repository for that transaction and disable conflicting
RPM Fusion NVIDIA repositories. The package names and transaction vary by
Fedora release; do not reuse old RPMs or remove the new driver.

## 2. Stop Nouveau from claiming the GPU

Add Nouveau's blacklist to all Fedora kernel entries:

```bash
sudo grubby --update-kernel=ALL \
  --args='rd.driver.blacklist=nouveau modprobe.blacklist=nouveau'
```

Confirm the arguments are saved:

```bash
sudo grubby --info=DEFAULT | grep '^args='
```

## 3. Reboot and verify NVIDIA before deleting any MOK

Keep Secure Boot enabled and reboot. Then run:

```bash
mokutil --sb-state
uname -r
modinfo -F signer nvidia
lspci -k -s <GPU PCI address>
nvidia-smi
```

Proceed only if Secure Boot is enabled, the module signer is `ublue kernel`,
the GPU is bound to `nvidia`, and `nvidia-smi` reports the GPU and driver.

## 4. Remove only the local akmods MOK

Find the local akmods certificate installed on the system and verify its
fingerprint against the MOK selected for deletion:

```bash
sudo find /etc/pki/akmods -type f -name '*.der' -print
sudo openssl x509 -inform DER -in /path/to/local-akmods-key.der \
  -noout -fingerprint -sha1
```

Queue deletion of that exact certificate:

```bash
sudo mokutil --delete /path/to/local-akmods-key.der
sudo mokutil --list-delete
```

At the prompt, set a one-time MOK Manager confirmation password. This is not
your Fedora login password. Reboot, choose the MOK deletion option in MOK
Manager, confirm the local akmods key, enter the one-time password, and reboot
again. Keep Secure Boot enabled.

## 5. Confirm Fortnite works

Verify the local key is no longer enrolled, while Secure Boot and NVIDIA
remain functional:

```bash
sudo mokutil --list-enrolled
mokutil --sb-state
modinfo -F signer nvidia
lspci -k -s <GPU PCI address>
nvidia-smi
```

Launch Fortnite and verify EAC starts. In the Fedora 45 KDE case this guide is
based on, the final system used the UBlue-signed NVIDIA driver with Secure
Boot enabled, and Fortnite launched after the local akmods MOK was removed.

## References

- [Easy Anti-Cheat Linux v2 requirements](https://onlineservices.epicgames.com/news/introducing-easy-anti-cheat-linux-v2)
- [UBlue akmods NVIDIA artifacts and installer](https://github.com/ublue-os/akmods/tree/main/build_files/nvidia)
- [Fedora MOK enrollment and deletion](https://docs.fedoraproject.org/en-US/quick-docs/mok-enrollment/)
