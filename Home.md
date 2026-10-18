# Naukri Profile Manager

Naukri Profile Manager is a self-hosted tool for automating selected Naukri.com profile updates. It combines a Node.js updater, a Python scheduler, and an optional Discord bot.

**Repository:** https://github.com/pratham-jaiswal/naukri-profile-manager

## Features

- Update your Naukri resume headline.
- Upload a resume to your Naukri profile.
- Store, list, and switch between PDF resumes.
- Schedule updates at randomized times within configured windows.
- Receive Discord notifications through a webhook.
- Manage updates and resumes using an optional Discord bot.
- Run manually or through a self-hosted GitHub Actions runner.

## How it works

The Python scheduler generates a daily schedule and installs update jobs into the Linux user's crontab. At each scheduled time, it invokes the Node.js updater. The updater performs the selected operation using the configured Naukri credentials.

The optional Discord webhook sends notifications. The optional Discord bot provides remote controls through slash commands.

## Deployment

The recommended deployment is an Ubuntu VM in Oracle Cloud.

1. [Create an Oracle Cloud VM](Oracle-Cloud-VM)
2. [Install and configure the project](Install-and-Configure)
3. [Configure the scheduler](Scheduler-and-Configuration)
4. [Set up Discord](Discord-Setup-and-Commands)
5. [Operate and update the deployment](Operations-and-Updates)
6. [Secure the installation and troubleshoot issues](Security-and-Troubleshooting)

## Requirements and limitations

- Ubuntu Linux VM with internet access.
- Node.js 24 or later, npm, Yarn, Python 3, and Git.
- Naukri login email, password, and profile ID.
- A PDF resume for resume-upload operations.
- Discord is optional.

The current implementation does not support Naukri accounts that require 2FA/MFA for the automated login flow. Review Naukri's terms and security requirements before using automation.

Oracle Cloud offers eligible Free Tier resources, subject to account eligibility, regional capacity, and current limits. Free Tier availability is not guaranteed for every shape or region.

## Security

Keep `.env`, private SSH keys, Naukri credentials, Discord bot tokens, webhook URLs, and personal resumes private. Never commit them to GitHub.

## Other documentation

- [Architecture and GitHub Action](Architecture-and-GitHub-Action)
- [Security and Troubleshooting](Security-and-Troubleshooting)