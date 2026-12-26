# Personal Manager

A private personal organizer for Android, for you and your family.
No account, no Google Play, no cloud: your data stays on your phone. The app updates itself from this repository's Releases.

## What it does

### 💰 Family Balance
Keep track of each family member's money.
- Add family members, each with a photo.
- Create income and expense categories, each with an icon.
- **Wallets**: say where each operation's money is kept or paid from (cash, card, food stamps, or your own), and record **transfers** between wallets, such as an ATM withdrawal.
- Record operations month by month and see each month's opening balance, running balance and closing balance, per member or for the whole family, in total or broken down by wallet.
- Filter the month by category and/or by wallet, to see, for example, what you spent on groceries or what's left in cash.
- **Trends**: month-end balance and monthly income vs. expenses as charts and a table, over any period you choose.
- A balance can never go negative, in any wallet: an expense larger than what's available there is refused.

### 📝 Notes
Save anything you want to find again later.
- Notes with a title, a description and attachments: images, audio, video and documents (up to 200 MB each).
- **Share to the app**: from any other app, share a screenshot, photo or file to *Personal Manager* and it becomes a note.
- Text inside images is recognized automatically, so screenshots can be found by what they say.
- **Search by meaning**, in Italian or English: searching "corso" finds a note titled "C course". It uses an optional language model (about 157 MB, downloaded once) that runs entirely on the phone and needs a 64-bit phone. Without it, search matches words, including file names.
- The notes list stays hidden until you search, so nobody looking at your screen sees all your notes at once.

### 📅 Planner
Plan your day hour by hour.
- Add tasks with a start time and an optional end time, and assign them to a family member.
- Get reminder notifications before a task starts, and mark it done right from the notification.
- Filter the day by member and track how many tasks are done.
- Duplicate a day to another date, or start from another day's plan.

### 🔒 Protected access
The app opens only after you unlock it with your fingerprint, your face, or the phone's PIN, pattern or password.

### 💾 Backup & restore
- Export all your data, photos and attachments included, to a single `.zip` file. Keep it on Google Drive or your computer.
- Import a backup on this phone or a new one.
- Before every import, the app saves a restore point automatically, so you can roll back if something went wrong.

### 🔄 Automatic updates
The app checks this repository for new versions when it starts and every 12 hours, and installs them when you tap *Download and install*. Before installing, it verifies each download's checksum and that it is signed with the same key as the installed app.

## Install

Requires **Android 9** or newer.

1. Open the [latest release](../../releases/latest) on your phone and download `app-release.apk`.
2. Open the downloaded file. If Android asks, allow your browser or file manager to **install unknown apps**.
3. Confirm the installation.

Later versions install from inside the app (*App updates* on the home screen). The first time, Android asks you to allow the app to install updates. After that, updates usually install without further prompts.

## Privacy and permissions

Nothing is sent anywhere: there are no accounts, no analytics and no ads. The app connects to the internet only to check for updates and to download the optional search model.

| Permission | Why |
|---|---|
| Internet | Check for updates and download the optional search model |
| Install packages | Install its own updates |
| Notifications | Task reminders and "new version available" alerts |
| Alarms & reminders (exact alarms) | Deliver task reminders on time |
| Run at startup | Re-arm task reminders after the phone restarts |

## What's new

Each version's changes are described on its [release page](../../releases).
