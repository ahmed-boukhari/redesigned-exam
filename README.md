# USMLE Quiz

A browser-based USMLE pharmacology and medical practice quiz with topic and difficulty filters.

The project contains 1,236 multiple-choice questions organized into broad medical subjects and finer subtopics. It is implemented as a single HTML page and runs directly in the browser.

## Features

- Filter questions by difficulty: Easy, Medium, Hard, or Real
- Browse questions across medical subjects such as pharmacology, microbiology, physiology, pathology, cardiology, and pediatrics
- Narrow the question bank by subtopic
- Randomize question order for each quiz
- Navigate between questions
- Reveal an explanation before submitting
- Track correct answers and show the final percentage
- Review every answer and its explanation after completing the quiz
- View medical diagrams and charts embedded in selected questions

## Technology

- **HTML5** for the page structure
- **CSS** for responsive styling and quiz states
- **JavaScript** for filtering, scoring, navigation, and quiz state
- **React 18** for UI rendering
- **Babel Standalone** to compile JSX in the browser
- **CDN-hosted libraries** from unpkg

No build system or package installation is required. The question bank and application logic are contained in `index.html`; the project is also suitable for hosting with GitHub Pages.

## Run locally

From the repository directory, start a local HTTP server:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080> in a browser.

You can also open `index.html` directly, although serving it over HTTP is recommended because the page loads React and Babel from CDNs.

## Project structure

```text
.
├── index.html  # Quiz UI, question bank, filters, and React application
├── img/        # Medical diagrams and charts used by quiz questions
├── README.md
└── LICENSE
```

## Using the quiz

1. Choose a difficulty and topic area.
2. Optionally choose a specific subtopic.
3. Start the quiz.
4. Select an answer or reveal the explanation.
5. Submit the answer, navigate through the remaining questions, and review the final score.

Question data is stored as an array of objects in `index.html`. Each question includes an ID, topic, difficulty, prompt, answer choices, correct answer index, and explanation. A question may also include an image path.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).