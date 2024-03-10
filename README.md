# Flutter Banking App UI

A modern, elegant banking app interface built with Flutter, featuring a clean design and smooth user experience. This project was developed during a live coding session on "**The Flutter Guys**" [YouTube channel](https://www.youtube.com/@flutterguys).

![flutter-guys-banking-app](https://github.com/monster555/flutter_guys_banking_app/assets/32662133/47711205-510c-4305-a6ff-bc308d04e210)

## 🚀 Features

### UI Components
- **Custom App Bar** - Personalized header with user name, notifications, and profile picture
- **Balance Card** - Beautiful gradient card displaying account balance with PayPal branding
- **Transaction List** - Scrollable list of recent transactions with icons and categorized labels
- **Bottom Navigation** - Clean navigation bar with Home, Profile, and Settings tabs
- **Elastic List View** - Smooth scrolling experience with elastic bounce effect

### Design Elements
- **Modern Material Design 3** - Following latest Material Design guidelines
- **Google Fonts Integration** - Using Poppins font family for typography
- **Gradient Backgrounds** - Custom blue gradient for the balance card
- **Transaction Icons** - Visual representation for different transaction types
- **Color-coded Transactions** - Green for income, red for expenses

## 📱 Screenshots

The app features a single main screen with:
- Personalized greeting in the app bar
- Account balance display with gradient background
- Recent transactions list with icons and amounts
- Bottom navigation for easy access to different sections

## 🏗️ Project Structure

```
lib/
├── core/
│   ├── constants.dart          # App colors and constants
│   └── extensions.dart         # DateTime and BuildContext extensions
├── data/
│   └── dummy_data.dart         # Sample transaction data
├── models/
│   └── transaction_model.dart  # Transaction data model
├── ui/
│   ├── home_page.dart          # Main home screen
│   └── widgets/
│       ├── balance_card/       # Balance card components
│       ├── custom_app_bar/     # Custom app bar components
│       └── transactions/       # Transaction list components
└── main.dart                   # App entry point
```

## 🛠️ Dependencies

- **flutter_svg**: ^2.0.9 - SVG image support
- **google_fonts**: ^6.1.0 - Custom font integration
- **flutter_elastic_list_view**: ^0.0.5+2 - Elastic scrolling effect
- **cupertino_icons**: ^1.0.2 - iOS-style icons

## 🧪 Testing

The project includes comprehensive testing:

### Unit Tests (`test/unit_test.dart`)
- Transaction model validation
- Date formatting extensions
- Transaction type properties
- Price formatting logic

### Widget Tests (`test/widget_test.dart`)
- Home page widget rendering
- Custom app bar components
- Transaction item widgets
- Balance card display

Run tests with:
```bash
flutter test
```

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.2.3)
- Dart SDK
- Android Studio / VS Code
- Android/iOS device or emulator

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/monster555/flutter_guys_banking_app.git
   cd flutter_guys_banking_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Platform Support
- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 🎨 Customization

### Colors
Modify app colors in `lib/core/constants.dart`:
```dart
class AppColors {
  static const Color darkBlue = Color(0xFF031A6E);
  static const Color lighterBlue = Color(0xFF0E3BDE);
}
```

### Fonts
Change the font family in `lib/main.dart`:
```dart
textTheme: GoogleFonts.poppinsTextTheme(context.textTheme),
```

### Transaction Data
Update sample data in `lib/data/dummy_data.dart` to customize the transaction list.

## 📺 Live Coding Session

This project was built live on "The Flutter Guys" YouTube channel, demonstrating:
- Flutter project structure best practices
- Widget composition and reusability
- State management patterns
- UI/UX design principles
- Testing strategies

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **The Flutter Guys** - For the live coding session and inspiration
- **Flutter Team** - For the amazing framework
- **Material Design** - For the design guidelines
- **Google Fonts** - For the Poppins font family

## 📞 Contact

For questions or suggestions, please open an issue on GitHub or reach out through the Flutter Guys community.

---

**Note**: This is a UI demonstration project and does not include actual banking functionality or real financial data processing.
