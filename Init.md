# Welcome to the flutter_unused_packages Wiki

This wiki will serve as a central resource for understanding, configuring, and getting the most out of **flutter_unused_packages**. Below, you’ll find helpful guides, tips, and best practices to ensure your Flutter projects remain free of unnecessary dependencies.

---

## Table of Contents
1. [Getting Started](#getting-started)
2. [Configuration](#configuration)
3. [Commands](#commands)
4. [FAQ](#faq)

---

## Getting Started
Ready to optimize your Flutter project? Here’s how:
1. **Install** the package:
   ```sh
   dart pub global activate flutter_unused_packages
   ```
2. **Initialize** the config:
   ```sh
   flutter_unused_packages --init
   ```
3. **Analyze** for unused dependencies:
   ```sh
   flutter_unused_packages --analyze
   ```
4. **Remove** them automatically:
   ```sh
   flutter_unused_packages --fix
   ```

Explore the [README](https://github.com/ErikMendesRc/flutter_unused_packages/blob/master/README.md) for detailed steps.

---

## Configuration
**flutter_unused_packages** uses a JSON file (`analize_unused_packages.json`) that specifies which directories to scan or ignore. Example:
```json
{
  "directories_to_analyze": ["lib", "bin", "test"],
  "directories_to_ignore": [
    "build",
    ".dart_tool",
    "android",
    "ios",
    "linux",
    "macos",
    "windows"
  ]
}
```
You can edit this file to suit your project’s structure.

---

## Commands

| Command                                 | Description                                           |
|-----------------------------------------|-------------------------------------------------------|
| `flutter_unused_packages --init`        | Generates the default config file                     |
| `flutter_unused_packages --analyze`     | Analyzes your Flutter project for unused dependencies |
| `flutter_unused_packages --fix`         | Automatically removes unused dependencies            |
| `flutter_unused_packages --help`        | Displays usage and command information               |

---

## FAQ

**Q: What happens if I remove a dependency accidentally?**
> You can restore it by running `dart pub add <dependency>` or by manually editing your `pubspec.yaml`.

**Q: Can I customize which directories are analyzed?**
> Absolutely! Edit the `analize_unused_packages.json` file to suit your needs.

**Q: Will protected dependencies like `flutter` be removed?**
> No. Certain essential packages (e.g., `flutter`, `flutter_test`) are excluded by default.

Have more questions? [Open an issue](https://github.com/ErikMendesRC/flutter_unused_packages/issues) or check out the [Discussions](https://github.com/ErikMendesRC/flutter_unused_packages/discussions).