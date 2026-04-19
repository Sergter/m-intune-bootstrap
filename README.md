# Ubuntu 24.04 setup

Use these steps on a fresh Ubuntu 24.04 install.

## Get the repo onto the machine
 
```bash
# 1. Install the minimum package needed if you plan to clone with git.
sudo apt update && sudo apt install -y git

# 2. If you already have a remote, clone the repo and enter it.
git clone <repo-url> m-intune-bootstrap
cd m-intune-bootstrap
```

If you do not have a remote yet, copy these files onto the machine however you prefer
and run the same bootstrap command from the repo root.

## Run bootstrap with bash

Run bootstrap as your normal user from the repo root. Do not run `sudo bash ./bootstrap`:
the scripts call `sudo` themselves when they need root, and some steps write into `$HOME`.

```bash
# 3. Run every script in bootstrap.d/ in filename order.
bash ./bootstrap

# 4. Re-source the shell so nvm/path changes are picked up.
exec bash -l
```

The top-level `bootstrap` runner executes every file in `bootstrap.d/` in sorted order
(`00-...`, `05-...`, `10-...`, and so on). It invokes them with `bash`, so neither yadm
nor executable file bits are required.

Bootstrap installs the shared Git/GCM defaults that used to live in the yadm-managed
global Git config. The user-specific Git identity and Azure DevOps org settings are
handled separately after the machine is enrolled.

## After Intune enrollment

After you finish device enrollment in Intune, run:

```bash
bash ./post-intune --name "Your Name" --email alias@microsoft.com --ado-org your-org
```

If you omit the flags, the script prompts for the same values interactively.

This writes your user-specific global Git settings:

- `user.name`
- `user.email`
- the Azure DevOps org-specific `azrepos:org/...` credential stanza

The script is rerunnable. Run it again if your alias, display name, or Azure DevOps org changes.

## Run a single step

If you only want one part of the setup, run that script directly:

```bash
bash ./bootstrap.d/05-base-packages
```

## Notes

- Bootstrap is intended to be rerunnable, but it makes system-level changes.
- Review `bootstrap` and `bootstrap.d/*` before running them on a machine you care about.
- Final manual steps are printed by `bootstrap.d/99-checklist`.