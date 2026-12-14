# AI Study Companion

![logo](logo.svg)

A grade-based learning app for Grades 1–12, built as a single static HTML page (no build step, no dependencies).

## Features
- Sign up in 4 steps (email + password, name + mobile, username + password, grade + level) and log in with email or username
- Subjects and chapters organised by grade band, with lessons adapted to grade and level
- Subject-aware AI tutor (rule-based, runs in the browser)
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
- Accounts and progress are stored in the browser's `localStorage` (demo only). Passwords are lightly hashed and are not secure; use a real backend for production.
- Curriculum data lives in the `B` object near the top of the script in `index.html`. Add chapters with `AT(band, subject, [...])` and subjects with `NS(band, subject, topics, questions)`.
