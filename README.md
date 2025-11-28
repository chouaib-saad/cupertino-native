# Cupertino Native Flutter

[![Build Status](https://github.com/chouaib-saad/cupertino-native/workflows/build/badge.svg)](https://github.com/chouaib-saad/cupertino-native/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Flutter](https://img.shields.io/badge/Flutter-%3E%3D3.0.0-blue.svg)](https://flutter.dev)

A powerful Flutter package providing native iOS Cupertino-style widgets and components with seamless platform integration. This package bridges the gap between Flutter's Cupertino widgets and native iOS design patterns.

## 🎯 Vision

Cupertino Native Flutter aims to provide developers with a comprehensive set of iOS-native styled components that feel natural on Apple devices while maintaining consistency across different iOS versions. By leveraging native platform capabilities and following Apple's Human Interface Guidelines, this package enables the creation of truly native iOS experiences within Flutter.

## 🚀 Features

- **Native iOS Components** - Complete set of Cupertino-style widgets that match native iOS design language
- **Platform Optimization** - Leverages native iOS capabilities for better performance and user experience
- **Dark Mode Support** - Full support for iOS light and dark appearance modes
- **Haptic Feedback** - Native haptic engine integration for tactile feedback
- **Method Channels** - Seamless communication between Flutter and native iOS code
- **Version Aware** - Smart fallbacks for different iOS versions
- **Theme System** - Comprehensive theming support with Material and Cupertino variants
- **Accessibility** - Full accessibility support following WCAG guidelines

## 🛠 Tech Stack

- **Framework**: Flutter (>=3.0.0)
- **Language**: Dart (^3.9.2)
- **Native Interop**: Swift with Method Channels
- **Design System**: Apple's Human Interface Guidelines
- **Testing**: Comprehensive widget and integration tests

## 📦 Installation

Add this to your package's `pubspec.yaml` file:

```yaml
dependencies:
  cupertino_native: ^0.1.0
```

Then run:

```bash
flutter pub get
```

## 🚀 Quick Start

### Basic Setup

```dart
import 'package:cupertino_native/cupertino_native.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return CupertinoApp(
      title: 'Cupertino Native Demo',
      theme: CupertinoThemeData(
        brightness: Brightness.light,
      ),
      home: const HomePage(),
    );
  }
}
```

## 📱 Supported Widgets

- ✅ Native Cupertino App Bar
- ✅ Native Tab Bar with smooth navigation
- ✅ Native Navigation Controller
- ✅ Native Context Menu
- ✅ Native Action Sheet
- ✅ Native Alert Dialog
- ✅ Native Date Picker
- ✅ Native Time Picker
- ✅ Native Segmented Control
- ✅ Native Switch
- ✅ Native Slider
- ✅ Native Text Fields
- ✅ Native Buttons
- ✅ Native Navigation Transitions

## 🎨 Design Principles

This package follows Apple's Human Interface Guidelines and provides:

1. **Native Look & Feel** - Authentic iOS design language
2. **Performance Optimization** - Native rendering for smooth animations
3. **User Familiarity** - Components users recognize from native iOS apps
4. **Accessibility** - Full support for VoiceOver and other accessibility features
5. **Consistency** - Unified API across all components

## 📱 iOS Version Support

- **iOS 13+**: Full support with Cupertino design
- **iOS 14+**: Enhanced features with system colors
- **iOS 15+**: Advanced capabilities including dynamic typography
- **iOS 16+**: Latest native components and effects

## ✅ Requirements

- Flutter SDK: >=3.0.0
- Dart SDK: ^3.9.2
- iOS 13.0 or higher

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. To contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Apple's Human Interface Guidelines
- Flutter community for valuable feedback
- Native iOS development best practices
- Design inspiration from modern iOS applications

## 👨‍💻 About the Author

**chouaib-saad** is a passionate Flutter and full-stack developer dedicated to creating beautiful, performant, and user-centric applications. This project represents a commitment to delivering authentic native iOS experiences through Flutter's powerful framework.

### Connect with me:
- 💼 **Portfolio**: https://chouaib-saad.vercel.app/
- 📧 **Email**: choiyebsaad2000@gmail.com
- 🐙 **GitHub**: https://github.com/chouaib-saad

---

**Copyright © 2025 chouaib-saad. All rights reserved.**
