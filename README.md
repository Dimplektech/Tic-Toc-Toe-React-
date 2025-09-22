# 🎮 Tic-Tac-Toe Game

A modern, interactive Tic-Tac-Toe game built with React and Vite. Features player name customization, game state tracking, and a clean, responsive UI.

## ✨ Features

- **Interactive Gameplay**: Click on squares to make your move
- **Player Customization**: Edit player names during the game
- **Game State Management**: Track all moves and game history
- **Win Detection**: Automatic detection of winning combinations
- **Draw Detection**: Recognizes when the game ends in a draw
- **Game Log**: View the complete history of moves
- **Restart Functionality**: Start a new game at any time
- **Responsive Design**: Works on desktop and mobile devices

## 🚀 Quick Start

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd 07-tic-tac-toe-starting-project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to play the game

## 🎯 How to Play

1. **Start the Game**: The game begins with Player 1 (X) taking the first turn
2. **Make a Move**: Click on any empty square to place your symbol
3. **Edit Player Names**: Click the "Edit" button next to any player name to customize it
4. **Win the Game**: Get three of your symbols in a row (horizontally, vertically, or diagonally)
5. **Game Over**: The game ends when someone wins or all squares are filled (draw)
6. **Restart**: Click "Rematch!" to start a new game

## 🏗️ Project Structure

```
src/
├── components/
│   ├── Player.jsx          # Player name display and editing
│   ├── GameBoard.jsx       # 3x3 game grid
│   ├── GameOver.jsx        # Game over screen with restart option
│   └── Log.jsx             # Game history display
├── assets/
│   └── react.svg           # React logo
├── winning-combinations.js  # Winning combinations logic
├── App.jsx                 # Main application component
├── index.jsx               # Application entry point
└── index.css               # Global styles
```

## 🛠️ Built With

- **React 19.0.0** - Frontend framework
- **Vite 4.4.5** - Build tool and development server
- **JavaScript (ES6+)** - Programming language
- **CSS3** - Styling
- **ESLint** - Code linting

## 🎨 Key Components

### Player Component
- Displays player name and symbol
- Allows inline editing of player names
- Shows active player highlighting

### GameBoard Component
- Renders the 3x3 grid
- Handles square selection
- Displays current game state

### GameOver Component
- Shows game results (winner or draw)
- Provides restart functionality

### Log Component
- Displays chronological list of all moves
- Shows which player made each move

## 🧠 Game Logic

The game implements several key algorithms:

- **Turn Management**: Automatically alternates between X and O players
- **Win Detection**: Checks all possible winning combinations after each move
- **State Derivation**: Calculates current game state from move history
- **Immutable Updates**: Uses functional programming principles for state management

## 📝 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint for code quality

## 🔧 Configuration

The project uses Vite for fast development and building. Configuration can be modified in:
- `vite.config.js` - Vite configuration
- `package.json` - Project dependencies and scripts
- `.eslintrc` - ESLint rules (if present)

## 🎯 Future Enhancements

Potential features to add:
- [ ] Score tracking across multiple games
- [ ] AI opponent with difficulty levels
- [ ] Animated moves and transitions
- [ ] Sound effects
- [ ] Different board sizes (4x4, 5x5)
- [ ] Online multiplayer functionality
- [ ] Game themes and customization

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built as part of a React learning project
- Inspired by the classic Tic-Tac-Toe game
- Uses modern React patterns and best practices

---

**Enjoy playing Tic-Tac-Toe! 🎉**
# Tic-Toc-Toe-React-
