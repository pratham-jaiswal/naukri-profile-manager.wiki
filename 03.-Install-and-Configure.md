This page installs Naukri Profile Manager on an Ubuntu VM and configures the Naukri account.

## 1. Update Ubuntu and install prerequisites

Connect to the VM over SSH, then run:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl ca-certificates build-essential python3 python3-venv python3-pip nano cron
```

Ensure the cron service is enabled and running:

```bash
sudo systemctl enable --now cron
systemctl status cron --no-pager
```

## 2. Install Node.js 24 and Yarn

The repository requires Node.js 24 or later. Install a supported Node.js 24 release using the official Node.js distribution instructions or a trusted version manager.

Verify:

```bash
node --version
npm --version
```

Install Yarn Classic, which is compatible with the repository's Yarn lockfile and setup script:

```bash
sudo npm install -g yarn@1.22.22
yarn --version
```

Do not regenerate the lockfile with npm. The setup script uses `yarn install --frozen-lockfile`.

## 3. Clone the repository

Choose a suitable location for the code:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/pratham-jaiswal/naukri-profile-manager.git
cd naukri-profile-manager
```

For a systemd service, use a stable absolute path. The examples in this guide use the repository at:

`/home/ubuntu/naukri-profile-manager`

If you use another path, substitute it consistently in commands and service configuration.

## 4. Create a resume directory outside the repository

Keep personal resumes outside the cloned codebase:

```bash
mkdir -p ~/naukri-data/resumes
chmod 700 ~/naukri-data
chmod 700 ~/naukri-data/resumes
```

Remember the full path:

`/home/ubuntu/naukri-data/resumes`

You can copy a PDF resume into this directory using `scp`, SFTP, or the Discord bot after it has been configured.

For example, from your local computer:

```bash
scp -i "/path/to/private-ssh-key.key" \
  "/path/to/your-resume.pdf" \
  ubuntu@PUBLIC_IP_ADDRESS:/home/ubuntu/naukri-data/resumes/
```

## 5. Find your Naukri profile ID

Before configuring the updater, obtain your Naukri profile ID. Use the project's profile-ID video guide:

https://github.com/user-attachments/assets/f99db49d-c8bf-4c2a-9cd2-0abff348d318

Also have your Naukri login email and password ready.

The current automated login flow does not support accounts requiring 2FA/MFA. Review your account's security settings and Naukri's requirements before using the tool.

Never put your password or profile ID in a public issue, screenshot, or commit.

## 6. Run setup

From the repository root:

```bash
npm run setup
```

The setup script:

- Installs JavaScript dependencies using Yarn.
- Builds the distributable updater bundle.
- Creates the Python virtual environment for the Discord bot.
- Installs the bot's Python dependencies.
- Creates `.env` from `.env.example` if it does not exist.
- Offers to prompt for configuration values.

You may enter values interactively or skip the prompts and edit `.env` manually.

## 7. Configure `.env`

Open the file:

```bash
nano .env
```

Use this template, replacing the placeholders:

```dotenv
ACTIONS_STEP_DEBUG=false

# Naukri credentials
INPUT_USERNAME=your-naukri-email@example.com
INPUT_PASSWORD=replace-with-naukri-password
INPUT_PROFILE_ID=replace-with-profile-id

# Updater settings
INPUT_MODE=both
INPUT_RESUME_HEADLINE=replace-with-resume-headline
INPUT_RESUME_PATH=/home/ubuntu/naukri-data/resumes/your-resume.pdf

# Optional Discord integrations
DISCORD_WEBHOOK_URL=
DISCORD_BOT_TOKEN=
DISCORD_USER_ID=
DISCORD_GUILD_ID=
```

The Naukri credentials and profile ID are required. A valid resume path is required for resume uploads. The headline must be provided for headline updates.

The Discord fields are optional. Leave them blank if you do not use Discord.

Protect the file:

```bash
chmod 600 .env
```

Do not commit `.env` to GitHub.

## 8. Configure the scheduler

Edit:

```bash
nano scheduler/config.json
```

The default configuration is:

```json
{
  "updates_per_day": 3,
  "windows": [
    {
      "start": "09:00",
      "end": "11:00",
      "action": "headline"
    },
    {
      "start": "13:00",
      "end": "15:00",
      "action": "resume"
    },
    {
      "start": "18:00",
      "end": "20:00",
      "action": "random"
    }
  ],
  "random_action_options": ["headline", "resume", "both"]
}
```

The first window guarantees a headline update, the second guarantees a resume upload, and the third randomly selects one of the configured actions.

Times use the VM's system-local timezone. There is no separate timezone setting in the current scheduler configuration.

See [Scheduler and Configuration](Scheduler-and-Configuration) before installing the schedule.

## 9. Validate configuration

Run:

```bash
npm run start:check
```

This validates the required Naukri configuration and reports whether the optional Discord integrations are configured. It does not start the scheduler or bot.

## 10. Start the application

```bash
npm run start
```

The start script validates configuration, generates the schedule, and starts or restarts the Discord bot service if all three bot settings are present and the service is configured.

**Important:** This command does not replace the need for the permanent daily cron entry documented in [Scheduler and Configuration](Scheduler-and-Configuration).

For unattended operation, the Discord bot should run under systemd rather than relying on an SSH terminal staying open.

## Next step

Configure and verify the scheduler before relying on automated updates.