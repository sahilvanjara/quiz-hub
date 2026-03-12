# 🎓 Course Quiz Hub

A fully self-contained quiz website for APL 524 (Programming Languages) and ASE 543 (Advanced Software Engineering). Built with vanilla HTML/CSS/JS — no frameworks, no build tools needed.

---

## 📁 File Structure

```
quiz-site/
├── index.html          ← The entire app (one file!)
└── data/
    ├── apl524.json     ← APL 524 questions (100 questions)
    └── ase543.json     ← ASE 543 questions (120 questions)
```

---

## ✨ Features

- **4 quiz modes** per course: Full Quiz, True/False Only, MCQ Only, Random 25
- **Instant feedback** — correct answer shown after every question
- **Explanation** for every single question
- **Progress bar** and live score counter
- **Results screen** with letter grade, score breakdown, and review of all missed questions
- **Shuffle** — questions are randomized every time
- **Dark mode** with a sleek, modern design

---

## 🚀 Step-by-Step: Deploy to GitHub Pages (FREE)

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** button (top right) → **New repository**
2. Repository name: `quiz-hub` (or any name you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload your files
**Option A — Using the GitHub website (easiest):**
1. On your new repo page, click **uploading an existing file**
2. Drag and drop your entire `quiz-site` folder contents:
   - `index.html`
   - `data/apl524.json`
   - `data/ase543.json`
3. Make sure the `data/` folder structure is preserved!
4. Scroll down, write a commit message like "Initial upload", click **Commit changes**

**Option B — Using Git (command line):**
```bash
# Install Git from https://git-scm.com if you haven't
cd quiz-site
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/quiz-hub.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Scroll down to **Pages** (left sidebar)
4. Under **Source**, select **Deploy from a branch**
5. Under **Branch**, select `main` and folder `/root`
6. Click **Save**

### Step 5 — Wait ~2 minutes, then visit your site!
Your site will be live at:
```
https://YOUR_USERNAME.github.io/quiz-hub/
```

GitHub will show you the URL in the Pages settings once it's deployed.

---

## ➕ Adding More Questions

Open either `data/apl524.json` or `data/ase543.json` and add to the `questions` array.

### True/False question format:
```json
{
  "id": 101,
  "question": "Java supports multiple inheritance.",
  "type": "tf",
  "answer": "false",
  "explanation": "Java does not support multiple inheritance of classes, only interfaces."
}
```

### Multiple Choice question format:
```json
{
  "id": 102,
  "question": "Which data structure uses LIFO order?",
  "type": "mcq",
  "options": ["Queue", "Stack", "Tree", "Graph"],
  "answer": 1,
  "explanation": "A Stack uses Last-In-First-Out (LIFO) order."
}
```

**Note:** `"answer"` in MCQ is the **index** of the correct option (0 = first option, 1 = second, etc.)

---

## ➕ Adding a New Course

1. Create a new JSON file in `data/`, e.g., `data/cs101.json`
2. Follow this structure:
```json
{
  "course": "CS 101",
  "title": "Intro to Computer Science",
  "color": "#10b981",
  "questions": [ ... ]
}
```
3. In `index.html`, find this section near line 290:
```javascript
const COURSES = [
  { file: 'data/apl524.json', accent: '#6C63FF' },
  { file: 'data/ase543.json', accent: '#FF6584' },
];
```
4. Add your new course:
```javascript
const COURSES = [
  { file: 'data/apl524.json', accent: '#6C63FF' },
  { file: 'data/ase543.json', accent: '#FF6584' },
  { file: 'data/cs101.json',  accent: '#10b981' },
];
```

---

## 🔄 Updating After Uploading to GitHub

If you add more questions later:
1. Edit the JSON file locally
2. Go to your GitHub repo → open the file → click the pencil ✏️ icon to edit, OR
3. Use Git: `git add . && git commit -m "Add more questions" && git push`

GitHub Pages will automatically redeploy within ~1 minute.

---

## 🛠️ Running Locally (optional)

Because the site fetches JSON files, you need a local server (not just double-click):

```bash
# Python 3
cd quiz-site
python -m http.server 8000
# Then open http://localhost:8000
```

Or use the VS Code **Live Server** extension.
