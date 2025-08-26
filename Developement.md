# Developement

## Contributing
Any help with fixing bugs or implementing new features is welcomed! All pull requests should be aimed to the `dev` branch.

Please follow the camelCase for functions, methods and variable names, and PascalCase for classes. Document the code when it is not self-commenting and write tests whenever possible (test-driven development is recommended, however not required :D).

If you need any help with implementation of your feature, open an issue and we'll be happy to help you.

### Tests
For testing, JUnit is used. All tests should be places in appropriate packages (unit vs instrumented tests). Please keep the tests simple, documented and named by their purpose.

## Translations
If you want to help translating ARDF Manager to another language, great! The easiest way to do so is with a Translation Editor in Android studio. However, if you don't want to download the whole IDE for just translating, download the [strings.xml](https://github.com/kolskypavel/ARDF-Manager/blob/main/app/src/main/res/values/strings.xml) file, translate it and open an issue with the new file uploaded. The development team will help you to set it upp with your localization.

For the future a simplification of translating is planned.

## Architecture
ARDF manager uses Room DB to store the app data. A more detailed overview of architecture is in the diagram bellow. Simply put, the `DataProcessor` singleton takes care of delegating all backend operations to appropriate workers. Communication between frontend and backend is handled in the `SelectedRaceViewModel`, which calls the appropriate DataProcessor suspend functions using Coroutines.

<img width="1151" height="794" alt="image" src="https://github.com/user-attachments/assets/b7e2f359-4ae7-4b1a-95ca-b113066c0c25" />
