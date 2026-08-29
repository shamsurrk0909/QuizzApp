# Quiz App by SRK

A fully functional quiz application built with React.js that allows users to test their knowledge with multiple-choice questions. The app provides instant feedback on answers, tracks scores, and includes a reset functionality for replayability.

---

## 📋 - Table of Contents

- [Demo](#demo)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Components](#components)
- [Styling](#styling)
- [Functionality](#functionality)
- [State Management](#state-management)
- [Data Structure](#data-structure)
- [Contributing](#contributing)
- [License](#license)

---

## 🎬 Demo

### Key Features Demonstrated:
- ✅ Interactive question interface
- ✅ Visual feedback (green for correct, red for incorrect)
- ✅ Score tracking
- ✅ Navigation between questions
- ✅ Reset functionality
- ✅ Beautiful UI with gradient background

---

## ✨ Features

- **Interactive Quiz Experience**: Navigate through multiple questions with intuitive controls
- **Instant Feedback**: Visual indicators show correct (green) and incorrect (red) answers
- **Score Tracking**: Real-time score display showing correct answers out of total questions
- **Single Selection**: Users can only select one option per question
- **Highlight Correct Answer**: When a wrong answer is selected, the correct answer is highlighted in green
- **Reset Functionality**: Restart the quiz at any time to try again
- **Responsive Design**: Clean, modern UI that works well on different screen sizes
- **Custom Fonts**: Uses Google Fonts (Poppins) for enhanced typography

---

## 🛠️ Technologies Used for the App

- **React.js** - Frontend framework
- **JavaScript (ES6)** - Programming language
- **CSS3** - Styling and animations
- **Vite** - Build tool and development server
- **Google Fonts** - Custom typography (Poppins)

---

## 💻 Installation

Follow these steps to get the project running on your local machine:

```bash
# 1. Create a new React project using Vite
npm create vite@latest

# 2. Name your project
Project name: quiz-app

# 3. Select framework
Framework: React

# 4. Select variant
Variant: JavaScript

# 5. Navigate to the project directory
cd quiz-app

# 6. Install dependencies
npm install

# 7. Start the development server
npm run dev

# 8. Open your browser and visit the provided URL (usually http://localhost:5173)
```

---

## 📁 Project Structure

```
quiz-app/
├── public/
│   └── index.html              # Main HTML file
├── src/
│   ├── assets/
│   │   └── data.js             # Quiz questions data
│   ├── components/
│   │   └── quiz/
│   │       ├── Quiz.jsx        # Main Quiz component
│   │       └── Quiz.css        # Quiz component styles
│   ├── App.jsx                 # Root component
│   ├── main.jsx                # Entry point
│   └── index.css               # Global styles
├── package.json                # Dependencies and scripts
└── README.md                   # Project documentation
```

---

## 🚀 Usage

### Basic Usage Flow

1. **Start the Quiz**: Launch the app to see the first question with four options
2. **Select an Answer**: Click on one of the four options
   - ✅ Correct answer: Turns green
   - ❌ Incorrect answer: Turns red, correct answer highlighted in green
   - 🔒 Selection locks after clicking (cannot change answer)
3. **Navigate**: Click the "Next" button to proceed to the next question
4. **View Score**: After the last question, see your total score (e.g., "Score: 3 out of 5")
5. **Restart**: Click the "Reset" button to start the quiz from the beginning

---

## 🧩 Components

### Quiz Component (`Quiz.jsx`)

| Element | Purpose |
|---------|---------|
| Container div | Main wrapper for quiz content |
| H1 Title | "Quiz App" heading |
| HR tag | Horizontal divider line |
| Question display | Shows current question with number |
| Options list | Four clickable answer choices |
| Next button | Navigates to next question |
| Score display | Shows results after completion |
| Reset button | Restarts the quiz |

### CSS Styling (`Quiz.css`)

| Class Name | Purpose |
|------------|---------|
| `.container` | Main quiz card styling |
| `.correct` | Green highlight for correct answers |
| `.wrong` | Red highlight for incorrect answers |
| `.index` | Centers question counter |

---

## 🎨 Styling

### Color Scheme

| Element | Color |
|---------|-------|
| Body Background | Linear gradient (blue tones) |
| Container Background | White |
| Correct Answer | Green (`#00d397`) |
| Incorrect Answer | Red (`#ff4a4a`) |
| Next Button | Purple (`#553f9a`) |

### Font

- **Poppins** from Google Fonts

---

## ⚙️ Functionality

### User Interactions

| Action | Result |
|--------|--------|
| Click option | Visual feedback (green/red) + score update |
| Click Next | Moves to next question or shows results |
| Click Reset | Restarts quiz from beginning |

### Behavior Rules

- Only one option can be selected per question
- Selection locks after clicking
- Correct answer highlighted when wrong answer is selected
- Score tracks number of correct answers

---

## 📊 Data Structures

### Question Data Format (`data.js`)

```javascript
export const data = [
  {
    question: "What is the capital of France?",
    option1: "London",
    option2: "Paris",
    option3: "Berlin",
    option4: "Madrid",
    answer: 2  // Correct option number (1-4)
  }
  // Add more questions as needed
];
```

### Adding New Questions

1. Open `src/assets/data.js`
2. Add a new object to the array
3. Include: `question`, `option1`-`option4`, `answer` (1-4)

---

## 🔧 State Management

| State | Purpose |
|-------|---------|
| `index` | Tracks current question position |
| `question` | Stores current question data |
| `lock` | Prevents multiple selections |
| `score` | Counts correct answers |
| `result` | Toggles between quiz and results |

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/AmazingFeature`
3. Commit changes: `git commit -m 'Add some AmazingFeature'`
4. Push to branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request


---

<div align="center">

**Built with ❤️ using React.js**

Happy Coding! 🚀

</div>
