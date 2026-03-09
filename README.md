# ♟️ Flutter Chess Game

A fully functional chess game built with Flutter and Dart, following Clean Architecture principles. Lightweight and elegant with minimal dependencies.

![chess](https://user-images.githubusercontent.com/19287188/172387937-5b248aad-498c-4f8a-a1af-05abdc04499a.gif)

## ✨ Features

- ♟️ **Complete Chess Logic** - All piece movements and game rules implemented
- 🎯 **Clean Architecture** - Separation of concerns with domain, data, and presentation layers
- 🎨 **Beautiful UI** - Smooth animations and intuitive interface
- 📱 **Cross-Platform** - Runs on Android, iOS, Web, and Desktop
- 🔄 **Turn-Based Gameplay** - Players alternate moves with visual feedback
- 📊 **Move Validation** - Legal move calculation for all chess pieces
- 🎮 **Game State Management** - Powered by [flutter_bloc](https://pub.dev/packages/flutter_bloc)

## 🏗️ Architecture

The project follows Clean Architecture principles:

- **Core** - Base classes and interfaces independent of chess logic
- **Domain** - Business logic including entities and use cases
- **Presentation** - UI components and state management with BLoC pattern

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (3.0 or higher)
- Dart SDK (2.17 or higher)

### Installation

```bash
# Clone the repository
git clone https://github.com/Suajay/flutter-chess-game.git

# Navigate to project directory
cd flutter-chess-game

# Install dependencies
flutter pub get

# Run the app
flutter run
```

## 🎮 How to Play

1. Launch the app
2. Select game mode from the home screen
3. Tap a piece to see available moves
4. Tap a highlighted square to move
5. Enjoy the game!

## 🛠️ Built With

- [Flutter](https://flutter.dev/) - UI framework
- [flutter_bloc](https://pub.dev/packages/flutter_bloc) - State management
- [Dart](https://dart.dev/) - Programming language

## 📋 Roadmap

- [x] Implement all chess piece movements
- [x] Turn-based gameplay
- [x] Move validation and legal move calculation
- [ ] Checkmate detection
- [ ] Stalemate and draw conditions
- [ ] AI opponent
- [ ] Move history and replay
- [ ] Online multiplayer

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 👨‍💻 Author

**Suajay**

- GitHub: [@Suajay](https://github.com/Suajay)

---

⭐ Star this repository if you find it helpful!
