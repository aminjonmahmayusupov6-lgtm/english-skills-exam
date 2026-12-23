# English Skills Exam

A responsive Uzbek-interface / English-content exam website with four separate sections:
- Grammar: 60 questions, 60-minute timer, shuffled question selection from a local bank.
- Reading: three passages and comprehension questions, shuffled per attempt.
- Writing: rotating prompts, word counter, and self-assessment rubric.
- Speaking: rotating prompts, timed response, browser microphone recording and playback.

## Run locally
Open `index.html` in a modern browser. Microphone recording requires HTTPS or localhost.

## Deploy to Render
1. Create a new GitHub repository named `english-skills-exam`.
2. Upload `index.html`, `README.md`, and `render.yaml`.
3. In Render choose **New + → Static Site** and connect the repository.
4. Render detects `render.yaml`; publish directory is `.`.
5. Every push to the selected branch triggers an automatic deploy.

## Current limitations
- Scores for Grammar and Reading are calculated locally.
- Writing and Speaking use transparent self-assessment rubrics. There is no AI evaluation service configured.
- Attempt history is stored in the current browser's local storage.