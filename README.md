# Navatics MITO — offline recovery patches

Navatics went bankrupt and shut down its cloud, which the Navatics app needs to
log in and to prove ownership of your drone — so the drone became unusable. These
four patches turn the stock **Navatics app v0.4.2** into a fully **offline** app
that works without that (dead) cloud.

This repo contains **only the patches** — no Navatics app code. You supply the
original APK and apply the patches to your own copy. Full instructions:
[`APPLYING_PATCHES.md`](APPLYING_PATCHES.md).

Apply them **in order** to the pristine smali produced by `apktool d`:

| # | File | What it does |
|---|------|--------------|
| 1 | `01-offline-account-login-bypass.patch` | Removes the dead-cloud account/login gates so the app will connect without an account. |
| 2 | `02-offline-auth-triggers.patch` | Makes the base + drone authentication actually fire when there is no logged-in cloud user. |
| 3 | `03-ownership-rebind-verify.patch` | **The core fix.** Re-binds the base and drone to a 32-byte owner UID this app controls, and verifies it (self-healing, verify-first). |
| 4 | `04-offline-dive-log-user.patch` | Gives the app a stable local user offline, so the Dive Log / Profile / Media screens work instead of dead-ending on "Please Login First". |

Each `.patch` file begins with a plain-English `WHAT THIS PATCH DOES` header
explaining every change before the actual diff.

Quick apply (from inside the decoded smali directory):

```bash
for p in /path/to/patches/0*.patch; do patch -p1 < "$p"; done
```

(`git apply` works too — both reproduce the final build byte-for-byte from the
pristine decompile.)

> **No per-drone customization needed.** The serial used for the one-time re-bind
> is read from the device itself at runtime, so the same patches work on any MITO.
> The only optional value is the 32-byte owner UID
> (`navaticsrepair000000000000000001`, must stay exactly 32 bytes). See patch 3's
> header and the guide.

## Legal

Right-to-repair patches for hardware you own, shared so other owners of this
abandoned device can keep using it. They contain no Navatics/SensePlay code —
only diffs. Not affiliated with or endorsed by Navatics or SensePlay.
