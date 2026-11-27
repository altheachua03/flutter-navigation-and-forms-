
# Week 15 – Navigation and Forms

**Name:** Althea Chua  
**Block:** 3.1BSIT  
**Activity:** Week 15 – Flutter Activity

## Project Description

This project is a simple Flutter application developed for the Week 15 Navigation and Forms activity.

The application demonstrates how to create and validate a registration form, navigate between screens, and pass user information from one screen to another.

## Objectives

- Create a registration form using Flutter.
- Use TextFormField widgets to accept user input.
- Implement form validation.
- Display appropriate error messages for invalid or empty inputs.
- Navigate between two screens using named routes.
- Pass registration information using route arguments.

## Application Features

### 1. Registration Form Screen

The registration screen allows users to enter the following information:

- Full Name
- Email Address

It also includes:
- Input validation for required fields.
- Email address format validation.
- Error messages when the input is invalid.
- A Submit button to proceed to the confirmation screen.

### 2. Confirmation Screen

After successfully submitting the form, the application displays a confirmation screen containing:

- Registration success message.
- Entered full name.
- Entered email address.
- Back button to return to the registration screen.

## Technologies Used

- Flutter
- Dart
- Visual Studio Code

## Concepts Implemented

- StatelessWidget and StatefulWidget
- TextFormField
- TextEditingController
- Form and GlobalKey
- Form Validation
- Named Routes
- Navigator.pushNamed()
- Navigator.pop()
- Route Arguments
- Data Passing Between Screens

## Project Structure

```text
project_name/
│
├── lib/
│   └── main.dart
│
├── android/
├── ios/
├── web/
├── test/
│
├── pubspec.yaml
└── README.md
```

## How to Run the Application

1. Open the project folder in Visual Studio Code.
2. Make sure Flutter is properly installed.
3. Open the terminal in the project directory.
4. Run the following command:

```bash
flutter pub get
```

5. Start the application using:

```bash
flutter run
```

## Expected Output

The application should display two screens:

1. **Registration Form** – Users enter their full name and email address. The application validates the information before proceeding.
2. **Confirmation** – The application displays a success message along with the submitted registration details.

## Conclusion

This activity demonstrates the basic implementation of navigation and forms in Flutter. It provides practical experience in handling user input, validating form data, navigating between screens, and passing information using route arguments.
