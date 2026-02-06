# AEM RDE Project

This project is an Adobe Experience Manager (AEM) application designed for deployment to a Remote Development Environment (RDE). 

## Project Structure

The project is organized into several modules:

- **ui.apps**: Contains the AEM application content structure, including components, templates, and resources.
- **ui.content**: Holds the content package structure, including pages and assets.
- **core**: Contains the Java source code for core functionality, including services and business logic.
- **it.tests**: Includes integration tests to ensure the application functions correctly in a deployed environment.
- **dispatcher**: Contains configuration files for the AEM Dispatcher, used for caching and load balancing.

## Setup Instructions

1. **Clone the Repository**: 
   Clone this repository to your local machine.

   ```
   git clone <repository-url>
   ```

2. **Build the Project**: 
   Navigate to the project root and run the following command to build all modules:

   ```
   mvn clean install
   ```

3. **Deploy to AEM**: 
   Deploy the built packages to your AEM instance using your preferred deployment method.

4. **Run Integration Tests**: 
   After deployment, run the integration tests to ensure everything is functioning as expected.

   ```
   mvn verify -P it.tests
   ```

## Usage Guidelines

- Ensure you have the necessary permissions and configurations set up in your AEM instance.
- Follow best practices for AEM development, including component development and content management.
- Refer to the individual module README files for specific instructions related to each module.

## Contributing

Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.