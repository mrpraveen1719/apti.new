# SkillCheck Institute Aptitude Assessment Portal

## Run in VS Code
1. Extract/open this folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html`.
4. Choose **Open with Live Server**.
5. Student flow: Home -> Registration -> Test -> Result.
6. Admin flow: Home -> Admin Portal -> Login -> Dashboard.

## Demo admin
Username: `admin`
Password: `admin123`

## Storage
This version uses browser `localStorage`, so it works without a backend/database.
Student results are stored in the browser used for the test. For a real institute deployment across multiple computers, replace localStorage with a backend + database.

## Source questions
All 33 questions are based on the supplied Aptitude Questions & Answers PDF:
15 Quantitative, 10 Logical Reasoning, 8 Verbal Ability.
