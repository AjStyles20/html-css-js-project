# Quiz Game

An interactive, multiple-choice quiz application with real-time scoring, progress tracking, and personalized results feedback.

## Overview
This quiz game provides an engaging way to test knowledge across various topics. Features include dynamic question loading, score tracking, progress visualization, and a results screen with personalized feedback based on performance.

## Features

✨ **Interactive Gameplay**
- Start screen with clear call-to-action
- Multiple-choice questions (4 options per question)
- Immediate feedback on answer selection
- Real-time score tracking

📊 **Progress Tracking**
- Visual progress bar showing completion percentage
- Current question counter (e.g., "Question 1 of 5")
- Live score display during gameplay
- Results summary showing final score

🎯 **Smart Results**
- Personalized feedback messages based on performance
- Final score display
- Restart functionality to replay the quiz

## Technologies Used
- **HTML5** - Semantic markup and structure
- **CSS3** - Responsive styling and animations
- **Vanilla JavaScript** - No frameworks or libraries

## How to Use

1. **Open the Application**
   - Open `index.html` in your web browser

2. **Start the Quiz**
   - Click the "Start Quiz" button on the welcome screen

3. **Answer Questions**
   - Read each question carefully
   - Click on your chosen answer from the four options
   - Watch your score update in real-time

4. **View Results**
   - After all questions are answered, view your final score
   - Check the personalized feedback message
   - Click "Restart Quiz" to try again

## File Structure
```
Quiz-Game/
├── index.html      # HTML structure and elements
├── style.css       # Styling and responsive design
├── script.js       # Game logic and interactivity
└── README.md       # This file
```

## Project Structure (Code)

### HTML Elements
- **Start Screen** - Initial welcome screen
- **Quiz Screen** - Question display, answer buttons, and progress bar
- **Result Screen** - Final score and feedback

### JavaScript Logic
- Question bank with answers and correct options
- Score calculation and tracking
- Screen state management
- Progress bar updates
- Personalized result messages based on score percentage

## Customization

### Adding More Questions
Edit the `quizQuestions` array in `script.js`:
```javascript
const quizQuestions = [
  {
    question: "Your question here?",
    answers: [
      { text: "Option 1", correct: false },
      { text: "Option 2", correct: true },
      { text: "Option 3", correct: false },
      { text: "Option 4", correct: false },
    ],
  },
  // Add more questions...
];
```

### Adjusting Results Messages
Modify the feedback logic in the `showResults()` function to customize messages based on score percentage.

### Styling
All visual styling can be customized in `style.css`. The application is responsive and works on desktop, tablet, and mobile devices.

## Browser Compatibility
- Chrome/Chromium (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)

## Learning Objectives
Building this project teaches:
- DOM manipulation and element selection
- Event listener implementation
- State management and tracking
- Dynamic content rendering
- Progress tracking and visualization
- Conditional logic for personalized feedback

## Future Enhancements
- Timer for each question
- Difficulty levels
- Category selection
- Local storage for high scores
- Leaderboard functionality
- Question shuffling
- Partial credit system

## License
MIT License

## Support
For questions or suggestions about this project, feel free to open an issue or submit feedback.
