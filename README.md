# AI Study Companion

![logo](logo.svg)

A grade-based learning app for Grades 1–12, built as a single static HTML page (no build step, no dependencies).

## Features
- Sign up in 4 steps (email + password, name + mobile, username + password, grade + level) and log in with email or username
- Subjects and chapters organised by grade band, with lessons adapted to grade and level
- Sage, an AI tutor that answers any question (live Claude AI when hosted as a Claude artifact; a basic built-in tutor elsewhere, such as GitHub Pages)
- Step-by-step AI lessons that re-teach (simpler, another example, different angle) until the learner understands
- Study-guide PDFs per subject, lesson PDFs and notes PDFs
- Voice commands (mic button) and read-aloud
- My Notes with AI summaries and self-tests
- Leaderboard of the top 10 learners (username and XP only), Focus Mode timer and Flashcards
- Quizzes: multiple choice and true/false with explanations and scores
- Personalised daily study planner
- XP, levels, badges and learning streaks
- Progress analysis: accuracy, completed chapters, weak areas, score trends
- Light and dark mode, mobile bottom tab bar

## Run locally
Open `index.html` in a browser.

## Deploy with GitHub Pages
1. Push these files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

## Notes
- Accounts and progress are stored in the browser's `localStorage`; passwords are salted and hashed (PBKDF2). See [PRIVACY.md](PRIVACY.md). Use a real backend for production.
- Curriculum data lives in the `B` object near the top of the script in `index.html`. Add chapters with `AT(band, subject, [...])` and subjects with `NS(band, subject, topics, questions)`.

## Voice commands
Tap the microphone and say, for example: "open quizzes", "start focus", "explain again", "another example", "read aloud", "got it", "next", or ask any question. Works in Chrome, Edge and Safari.
