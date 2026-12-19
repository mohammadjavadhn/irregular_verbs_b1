# Speakout B1 Irregular Verbs Quiz

A proctored, offline-ready, single-file HTML5 irregular verbs exam built specifically for **Speakout 3rd Edition B1** (Student's Book, p. 174). Designed to prevent mobile keyboard suggestions and tab-switching during classroom or remote assessments.

**Designed & Authored by Teacher Hassani-Nejad**

---

## Key Features

- **Exact 77-Verb Speakout B1 Table:** Covers every irregular verb from *Speakout 3rd Edition B1* (`be` through `write`), accepting valid slash variants (`burnt/burned`, `earned/earnt`, `learned/learnt`, `spilled/spilt`) and `was`/`were` for `be`.
- **20-Second Per-Verb Timer:** Automatically submits each verb when time expires.
- **Zero-Suggestion Built-in QWERTY Keyboard:** Uses custom focusable answer fields and an on-screen Wordle-style keyboard so Android/iOS predictive text, autocorrect, and swipe-typing never appear. Desktop users can type normally with a physical keyboard (`Tab` to switch fields, `Enter` to submit).
- **Multi-Layer Anti-Cheat Proctoring:**
  - Fullscreen lock (with graceful fallback on unsupported mobile browsers).
  - Tab/app-switch and focus-loss detection with a live **Away-Time Stopwatch**.
  - Split-screen and Developer Tools viewport monitoring.
  - Dynamic diagonal student watermark & privacy blur shield.
  - 2-strike automatic exam termination.
  - Persistent dual-storage (`localStorage` + `IndexedDB`) attempt counter.
  - **Strict Exam Mode** enabled by default (hides answer keys during and after the quiz).
- **SHA-256 Verification Receipt & Telegram Sharing:** Generates a high-DPI PNG result card stamped with a deterministic `#HN-XXXXXX` verification code, `VERIFIED CLEAN` / `FLAGGED` integrity badge, attempt number, warnings, away time, and average speed—ready for one-tap Telegram submission.

---

## Teacher Configuration

Open `speakout-b1-irregular-verbs-quiz.html` and edit the `TEACHER_CONFIG` block near the top of the `<script>` tag to customize:

- `classPin`: Set a session PIN (e.g., `"B12026"`) to lock quiz access until class begins.
- `strictExamMode`: Set to `true` for graded exams or `false` for practice mode with answer review.
- `secondsPerVerb`: Default is `20`.
- `maxWarnings`: Default is `2`.
- `googleSheetsWebhookUrl`: Optional Google Apps Script Web App URL for silent auto-logging.
- `telegramBotToken` & `telegramChatId`: Optional Telegram Bot credentials for automatic teacher alerts.

---

## Deployment on GitHub Pages

1. Upload `speakout-b1-irregular-verbs-quiz.html` to your repository (rename to `index.html` for a clean root URL).
2. Enable **GitHub Pages** under **Settings → Pages** (`main` branch, `/ (root)`).
3. Share the live link with your students.

---

## License

Created for educational and classroom use by **Teacher Hassani-Nejad**.