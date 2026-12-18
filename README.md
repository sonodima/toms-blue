# toms-blue

This is the OS I run on my PC. It's Fedora Silverblue with my stuff baked in: the Nvidia drivers, the apps I use, and the few kernel tweaks that games with Easy Anti-Cheat want. It gets rebuilt every morning on top of Universal Blue's images, so I don't have to think about it.

With Secure Boot on, the Nvidia driver only loads once Universal Blue's key is enrolled, so do that before switching: `ujust enroll-secure-boot-key` if you're already on a Universal Blue image, otherwise grab [the key](https://github.com/ublue-os/akmods/raw/main/certs/public_key.der) and run `sudo mokutil --import public_key.der`. The password is `universalblue`, and you confirm it in the blue screen at the next reboot.

Then, from any Silverblue install:

```bash
bootc switch ghcr.io/sonodima/toms-blue:latest
```

Reboot, then run the same command again with `--enforce-container-sigpolicy` so updates are signature-checked from then on. Stick with `bootc` for updates too, otherwise the kernel arguments don't get applied.

For a fresh install, run the iso workflow from the Actions tab and grab the ISO from the run's artifacts.
