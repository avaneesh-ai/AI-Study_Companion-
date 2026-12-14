# Privacy and Security

- **No personal data is stored in this repository.** It contains only code, a logo and documentation. Never commit exported user data, `.env` files or keys.
- **Learner data stays on the learner's own device.** Accounts, progress and settings are saved in the browser's `localStorage`. Nothing is sent to any server by the app itself.
- **Passwords are never stored in plain text.** New accounts use salted PBKDF2-SHA-256 (150,000 rounds) through the browser's Web Crypto API. Repeated wrong logins trigger a 30-second lock. Login errors never reveal whether an account exists.
- **The leaderboard shares only a username and an XP total.** Email, mobile number, name, grade and passwords are never shared. Learners can switch on "Hide my username from the leaderboard" in Settings.
- **The AI tutor receives only the learner's question, recent chat, grade, level and subject.** It is never given a name, email or mobile number. Learners should not type personal details into the chat.
- **Limits:** `localStorage` can be read by anyone who uses the same browser profile, and a static site cannot verify leaderboard scores. For a real school deployment, add a secure backend with proper authentication, server-side score checks and parental consent where the law requires it.

To report a security problem, open a private security advisory on the repository.

- **Voice and notes:** speech recognition is handled by the browser's own speech service and nothing is saved by this app. Notes are sent to the AI only when the learner presses an AI button.
