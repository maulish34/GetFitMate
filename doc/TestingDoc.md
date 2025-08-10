# Testing Documentation

## How to Run Tests

1. Follow the steps of setup in `README.md` to the setting up dependencies stage.
2. In the terminal, to run all test suites: `npm test`
3. In the terminal, to run a single test suite: `npm test – ‘screenname.test.js’`

Find the relevant test files in the `__tests__` directory of the root directory.

## Unit Testing

Unit testing was employed via the Jest package for React Native. Within the project, there is a limited implementation of unit tests checking validation, navigation, and rendering for each tested screen.

As a JavaScript application, a majority of the important features for user and database interaction were reliant on asynchronous, promise, and await constructs. This impacted testing, as although it is possible to test these functions, minor changes in development often affected whole test suites, as promises relied on for test functions would break. This complexity and instability is the reason for the limited range of unit tests.

For the screens tested, an initial test to prove the screen renders correctly is completed. Then relevant screens with fields with validation are tested for edge cases to prove that they correctly stop invalid data from being passed. Finally, testing is carried out to verify user interaction (e.g., pressing buttons to create alerts, navigation) produces the correct result.

### Snapshot Testing

For this project, we chose to not use Snapshot unit testing. This is a form of unit test that renders the screen and compares the rendered product against a stored standard snapshot for the screen. This testing method is suitable for stable projects, where design components have been established and are not meant to be changed. However, for this project, this would be unsuitable, as UI components were updated regularly throughout development.

## Manual Testing

Throughout the development period, the project was tested extensively via manual testing. Although less thorough than unit testing, manual testing is able to provide a more comprehensive analysis of the dynamic functionality of a rapidly developed mobile app. Furthermore, manual testing allows developers to test usability, performance, and device compatibility.

The project was evaluated and tested on the original requirements stated in the Technical Design Document.

### Functionality Testing

As functionalities were added to the application, it would be rendered instantly on an emulator for the developers to test each aspect and use case. Then, once the functionalities for a developer's task were created, they would present the code to another developer, who would then manually test and provide feedback for areas to be changed.

### Usability Testing

As styles for screens and UI were developed, they would be rendered in an emulator. Usability was tested by using contrast comparators to make sure that text and icons were visible according to AA of the WCAG. Additionally, buttons, text fields, and other interactive components were tested for usability (e.g., size of pressable area).

### Performance Testing

With regards to performance of the database functions and user interactions, tests were carried out to verify that components were rendered in an acceptable time period.

### Device Compatibility

We developed and tested the application on an emulated Android 14.0 phone. Then later in development, the application was deployed onto a range of Android devices with different OS specifications. On all of these devices, the application ran without error and adapted to screen sizes.
