Naukri Profile Manager updates your Naukri resume headline and resume from a
computer you control. The recommended deployment is a Linux virtual machine
(VM). This guide uses Oracle Cloud for its VM screenshots, but the software is
not tied to Oracle: use another Linux VM if you already have one.

**Repository:** https://github.com/pratham-jaiswal/naukri-profile-manager

## Choose how to use it

| Option                          | What it does                                                       | Required?                    |
| ------------------------------- | ------------------------------------------------------------------ | ---------------------------- |
| Node.js updater                 | Changes your Naukri headline or uploads a resume.                  | Yes                          |
| Python scheduler and Linux cron | Runs updates at randomized times in configured windows.            | For unattended daily updates |
| Discord webhook                 | Sends scheduler notifications to a Discord channel.                | No                           |
| Discord bot                     | Provides private slash commands for updates and resume management. | No                           |
| GitHub Action                   | Runs the updater from a workflow instead of the VM scheduler.      | Alternative                  |

You can use the scheduler without Discord. The webhook and bot are separate:
the webhook only sends notifications; the bot provides remote controls.

## Follow the setup guide

1. [Create or choose a Linux VM](01.-Oracle-Cloud-VM-Setup). If you already
   have a Linux VM, skip the Oracle Cloud account and VM-creation steps.
2. [Install and configure the project](02.-Install-and-Configure).
3. [Configure and install the daily schedule](03.-Scheduler-and-Configuration).
4. Optional: [Set up Discord notifications or the bot](04.-Discord-Setup-and-Commands).
5. [Operate and update the installation](05.-Operations-and-Updates).
6. Use [Security and Troubleshooting](06.-Security-and-Troubleshooting) when
   securing the server or diagnosing a problem.

For the GitHub Action alternative or a component overview, see
[Architecture and GitHub Action](07.-Architecture-and-GitHub-Action).

## What you need

- A Linux VM with internet access. The steps use Ubuntu; Oracle Cloud is only
  the provider shown in the VM walkthrough.
- Node.js 24 or later, npm, Yarn Classic, Python 3 with `venv`, Git, and Bash.
- Your Naukri login email, password, and profile ID.
- A PDF file for resume-upload operations.
- Linux `cron`/`crontab` for unattended scheduled updates. A systemd service is
  used if you want the Discord bot to keep running in the background.

The setup script can create `.env` and prompt for values, or you can create and
edit the file yourself. Do not share or commit it.

## Limitations and safety

The current automated login flow does not support Naukri accounts that require
2FA/MFA. Review Naukri's terms and security requirements before using
automation. GitHub-hosted runners may not be able to reach Naukri reliably; a
self-hosted VM or runner in a suitable region may be needed.

Oracle Cloud may offer eligible Free Tier resources, depending on account
eligibility, regional capacity, and current limits. Check the current cost and
eligibility in the Oracle Console; availability is not guaranteed.

Keep `.env`, private SSH keys, Naukri credentials, Discord tokens, webhook URLs,
and personal resumes private. Never commit them to GitHub.
