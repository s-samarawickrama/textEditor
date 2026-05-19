# Text Editor

A code editor for Android built with Jetpack Compose. Write, edit, save, and compile code directly on your device across multiple programming languages.

---

## Features

**Editor**
- Syntax highlighting for Kotlin, Java, Python, C, and C++
- Keywords loaded from an XML resource file, making it easy to extend language support
- Undo and redo with a history of up to 50 states
- Live status bar showing line number, column, total lines, word count, and character count

**File management**
- Save files to the app's external storage directory with the correct extension auto-applied based on the selected language
- Open any previously saved file, with automatic language detection from the file extension

**Find and replace**
- Search for text with optional case-sensitive matching
- Navigate between results with previous and next controls
- Replace a single occurrence or all occurrences at once

**Compilation via ADB**
- Save and compile the current file by writing it to a designated directory and creating a `request.txt` trigger file
- An output monitor polls for a corresponding `output.txt` file and displays the compiler result in a dialog
- Compilation status shown as success or error with the full output

---

## Requirements

- Android 9 (API 28) or higher
- Compiled against SDK 36, targeting SDK 35

---

## Tech stack

- Kotlin
- Jetpack Compose with Material 3
- Material Icons Extended
- Compose BOM 2024.09.00

---

## Project structure

```
app/src/main/
  java/com/example/myapplication/
    MainActivity.kt          -- entire application: editor, syntax highlighter, dialogs, file I/O
    ui/theme/
      Color.kt
      Theme.kt
      Type.kt
  res/
    xml/
      keywords_all_languages.xml  -- keyword definitions for all supported languages
    values/
      strings.xml
      colors.xml
      themes.xml
```

---

## Getting started

1. Clone the repository and open the project in Android Studio.
2. Let Gradle sync and resolve dependencies.
3. Run the app on a device or emulator running Android 9 or above.

To compile code from within the app, an ADB connection or compatible host-side script must be listening for `request.txt` in the following directory on the device:

```
/storage/emulated/0/Android/data/com.example.myapplication/files/code/
```

The host script should compile the requested file and write the output to `output.txt` in the same directory. The app polls for this file and displays the result automatically.

---

## Supported languages

| Language   | File extension |
|------------|---------------|
| Plain Text | .txt          |
| Kotlin     | .kt           |
| Java       | .java         |
| Python     | .py           |
| C          | .c            |
| C++        | .cpp          |

---

## Adding a new language

1. Open `app/src/main/res/xml/keywords_all_languages.xml`.
2. Add a new `<language name="yourlanguage">` block with `<keyword>` entries.
3. Add the language name and file extension to the `languageExtensions` map in `MainActivity.kt`.
4. Add the language name to the `languages` list in the `TextEditorApp` composable.

---

## License

This project does not currently include a license file.
