MediShop Playwright Automation Framework
An end-to-end test automation framework for the MediShop e-commerce application, built using Playwright, TypeScript, Cucumber BDD, and Allure Reporting.
The framework is designed to automate critical e-commerce workflows using reusable components, maintainable test scripts, structured test data, and detailed execution reports.
Project Overview
This project demonstrates a scalable approach to automating an e-commerce application.
It covers key business workflows such as:
User login and authentication
Product search and category validation
Adding products to the shopping cart
Removing products from the cart
Cart validation
Checkout process
Order confirmation
The framework follows the Page Object Model (POM) design pattern and uses Cucumber BDD for readable test scenarios and reusable step definitions.
Technology Stack
TechnologyPurposePlaywrightBrowser automationTypeScriptProgramming languageCucumber BDDBehavior-driven testingNode.jsRuntime environmentAllureTest reportingGitVersion controlGitHubSource code managementVS CodeDevelopment environment
Framework Architecture
MediShop_Playwright_Automation/
│
├── features/
│   ├── Cart.feature
│   ├── Checkout.feature
│   ├── Login.feature
│   └── ProductSearch.feature
│
├── pages/
│   └── Page Object Classes
│
├── stepDefinitions/
│   ├── cartstepdefinition.spec.ts
│   ├── checkoutstepdefinition.spec.ts
│   ├── loginstepdefinition.spec.ts
│   └── productsstepdefinition.spec.ts
│
├── testdata/
│   ├── CartData.json
│   ├── CheckoutData.json
│   ├── loginData.json
│   └── productData.json
│
├── utils/
│   ├── fixtures.ts
│   └── hooks.spec.ts
│
├── generative-ai/
│   └── Scenario generation utilities
│
├── videos/
│
├── cucumber.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── .gitignore
└── README.md
Key Features
1. Page Object Model (POM)
Separates page locators and actions from test scenarios.
Improves code reusability and maintainability.
Reduces duplication across test scripts.
2. Cucumber BDD
Uses feature files written in Gherkin syntax.
Separates business scenarios from automation implementation.
Supports reusable step definitions.
3. Cross-Browser Testing
Supports execution across Chromium, Firefox, and WebKit, subject to browser configuration.
Helps validate application behavior across different browsers.
4. Test Data Management
Maintains test data separately using JSON files.
Supports reusable and data-driven test scenarios.
5. Hooks and Fixtures
Uses Cucumber hooks for browser and test lifecycle management.
Initializes and manages browser, context, and page objects.
Supports test cleanup after execution.
6. Allure Reporting
Generates detailed execution reports.
Provides test status, execution details, and available attachments.
Helps analyze failed and passed scenarios.
7. Generative AI Utilities
Includes a dedicated directory for AI-assisted test scenario generation utilities.
Prerequisites
Make sure the following tools are installed:
Node.js (LTS version recommended)
npm
Git
Visual Studio Code
Supported browser dependencies for Playwright
Installation
1. Clone the repository
git clone https://github.com/AnikettKQA/Medishop-Playwright-Automation.git
2. Navigate to the project directory
cd Medishop-Playwright-Automation
3. Install dependencies
npm install
4. Install Playwright browsers
npx playwright install
Test Execution
Run all test scenarios
npm test
Run tagged scenarios
If tag support is configured in the Cucumber configuration:
npm run test:smoke
Run the available test scripts
Refer to package.json for the exact scripts configured in this project.
Allure Reporting
Generate Allure Report
npm run report:allure
View Allure Report
If the generated report is available in the allure-report directory:
npx http-server allure-report -p 8080
Open the following address in your browser:
http://localhost:8080
Note: The report generation and serving commands depend on the installed Allure CLI and project configuration.
Test Coverage
ModuleTest CoverageLoginValid and invalid login scenariosProduct SearchProduct search and category validationShopping CartAdd, remove, and clear cart itemsCheckoutCheckout workflow and order confirmation
Framework Design Principles
Page Object Model
Reusable step definitions
Separation of test data and automation logic
Modular framework structure
Maintainable and readable test scenarios
Centralized browser and test lifecycle management
Detailed test execution reporting
Best Practices
Keep locators and page actions inside page classes.
Use meaningful names for test scenarios and step definitions.
Maintain test data separately from automation logic.
Avoid hard-coded credentials and sensitive information.
Use Git for version control.
Review failed test results and execution logs.
Keep the framework modular and maintainable.
Future Enhancements
The following improvements can be considered as the framework evolves:
API automation integration
CI/CD pipeline integration using GitHub Actions
Enhanced failure screenshots and video attachments
Environment-based configuration
Advanced test data management
Test execution parallelization
Improved AI-assisted test scenario generation
Author
Aniket Karkade
QA Automation Engineer | Playwright | TypeScript | Selenium | API Testing | Cucumber BDD
GitHub: https://github.com/AnikettKQA
This project is developed for learning, demonstrating, and showcasing modern end-to-end test automation practices.
 

 