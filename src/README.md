<div align="center">

# ExerHTML — Quiz Practice Generator

**A browser-based, offline-capable quiz practice system — zero dependencies, ready to use.**

[简体中文](README.zh-CN.md) · [Report Bug](../../issues) · [Request Feature](../../issues)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=fff) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=fff)![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000)![License](https://img.shields.io/badge/license-MIT-blue)

---

**ExerHTML** is a pure frontend quiz practice application. Import questions from a CSV file, answer with instant feedback, track your progress, and export everything as a standalone HTML file — no server, no build step, no npm install.

---

## Features

|                                   |                                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------- |
| 📥**CSV Import**            | Drag-and-drop or click to upload; built-in template available for download                |
| 🔤**Three Question Types**  | Single choice, multiple choice, and true/false                                            |
| 📊**Real-time Progress**    | Progress bar, question counter, side drawer with color-coded question status              |
| 🏷️**Question Flagging**   | Mark questions for review with a flag; jump to the next flagged question instantly        |
| ⚡**Instant Feedback**      | See correct/incorrect results and explanations immediately after answering                |
| ⌨️**Keyboard Navigation** | Left/right arrow keys to navigate between questions                                       |
| 🌓**Dark / Light Theme**    | Toggle with one click; preference persisted                                               |
| 💾**Standalone Export**     | Export your quiz session as a self-contained HTML file — works offline                   |
| 🔒**Progress Persistence**  | All answers and flags saved to `localStorage`; closing the browser won't lose your work |

## Screenshots

> *Coming soon — the app is a single HTML file, open it directly in your browser to try it out.*

## Question Format

Place your questions in a CSV file with the following columns:

| Column       | Description                                        | Example                                     |
| ------------ | -------------------------------------------------- | ------------------------------------------- |
| `题目类型` | Question type:`单选题` / `多选题` / `判断题` | `单选题`                                  |
| `题目`     | Question text                                      | `Which of the following is a DoS attack?` |
| `选项A`    | Option A                                           | `Port scanning`                           |
| `选项B`    | Option B                                           | `Denial of Service`                       |
| `选项C`    | Option C (optional)                                | —                                          |
| `选项D`    | Option D (optional)                                | —                                          |
| `正确答案` | Correct answer letter(s)                           | `B` or `ABD`                            |
| `解析`     | Explanation (optional)                             | `Because...`                              |

> **Tip:** Click **Download Template** inside the app to get a sample CSV with example questions.

### True/False Specifics

For true/false questions, the format is fixed:

- Option A = **True** (正确)
- Option B = **False** (错误)
- The answer column accepts `对` / `A` (True) or `错` / `B` (False)

## Usage

```
1. Import  ──>  2. Start   ──>  3. Answer  ──>  4. Review
```

| Step                 | Action                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **1. Import**  | Drag a CSV file onto the upload area, or click to browse. Click**Download Template** for an example.           |
| **2. Start**   | Review the preview and click**Start Quiz**.                                                                    |
| **3. Answer**  | Click an option (single/judge) or select multiple then click**Confirm** (multi). Feedback appears immediately. |
| **4. Flag**    | Click the 📌 icon to flag a question. Use ⏭ to jump to the next flagged question.                                   |
| **5. Track**   | Open the side drawer (☰) to see all questions: gray = unanswered, green = correct, red = wrong.                     |
| **6. Export**  | Click**Export as HTML** to save your current progress as a standalone file.                                    |
| **7. Results** | View your score, correct/incorrect counts, and a list of wrong answers.                                              |

## Getting Started

Since ExerHTML is a single HTML file with no dependencies:

```bash
# Open directly in your browser
open src/index.html

# Or serve via any static server
cd src && python3 -m http.server 8080
# Then visit http://localhost:8080
```

## Technical Stack

- **Pure HTML / CSS / JavaScript** — no frameworks, no build tools, no server
- **localStorage** — for progress persistence
- **Self-contained export** — exported HTML includes all styles and scripts inline
- **Browser support** — Chrome 80+, Firefox 75+, Safari 13+, Edge 80+

## Project Structure

```
src/
├── index.html          # Main application (single file)
├── README.md           # This file
└── README.zh-CN.md     # Chinese documentation
```

## License

Distributed under the MIT License. See `LICENSE` for more information.
