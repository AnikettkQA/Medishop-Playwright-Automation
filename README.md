MediShop Playwright Automation Framework
A scalable end-to-end test automation framework for the MediShop e-commerce application, built using Playwright, TypeScript, Cucumber BDD, and Allure Reporting.
The framework follows the Page Object Model (POM) design pattern and supports reusable step definitions, structured test data, browser-based execution, and detailed test reports.
Technology Stack
TechnologyPurposePlaywrightBrowser automationTypeScriptProgramming languageCucumber BDDBehavior-driven test developmentGherkinWriting test scenariosAllureTest execution reportingFaker.jsDynamic test data generationGoogle Generative AIAI-assisted test scenario generationdotenvEnvironment configurationGit & GitHubVersion control
Key Features
Page Object Model: Maintains reusable page classes and separates UI interactions from test scenarios.
BDD Implementation: Uses Cucumber feature files with readable Given-When-Then scenarios.
Cross-Browser Testing: Supports browser execution through Playwright.
Reusable Step Definitions: Reduces code duplication across test scenarios.
Test Data Management: Maintains test data separately from automation logic.
Allure Reporting: Generates detailed execution reports.
Screenshot and Video Evidence: Supports capturing execution evidence through test hooks.
AI-Assisted Utilities: Includes a dedicated directory for AI-assisted test scenario generation.
Maintainable Architecture: Organizes features, page objects, step definitions, and utilities into separate modules.
Project Structure
MediShop_Clean_Project/
│
├── allure-report/
├── allure-results/
│
├── features/
│   ├── Cart.feature
│   ├── Checkout.feature
│   ├── ProductSearch.feature
│   └── Login.feature
│
├── generative-ai/
│   ├── generateScenarios.ts
│   └── generateScenarios.txt
│
├── pages/
│   ├── CartPage.ts
│   ├── CheckoutPage.ts
│   ├── LoginPage.ts
│   └── ProductsPage.ts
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
├── videos/
│
├── .cursorignore
├── .gitignore
├── cucumber.json
├── package.json
├── package-lock.json
├── project-context.md
├── README.md
└── tsconfig.json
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
Run all Cucumber scenarios
npm test
Run tagged scenarios
The framework includes a tagged execution script:
npm run test:headed
This executes scenarios tagged with @headed, as configured in the package scripts.
Allure Reporting
The framework uses Allure for test execution reporting.
1. Generate the Allure report
npm run report:allure
2. Open the generated report
If the Allure CLI is installed, execute:
allure open allure-report
The report provides an overview of test execution, scenario status, and available execution details.
Framework Design Principles
The framework follows these principles:
Page Object Model: Keeps locators and page actions inside page classes.
BDD Architecture: Uses feature files and reusable step definitions.
Separation of Concerns: Separates test scenarios, test data, and automation logic.
Reusable Components: Encourages reusable methods and maintainable code.
Test Evidence: Supports screenshots and video attachments through hooks.
Version Control: Uses Git and GitHub to maintain project history.
Future Enhancements
The following improvements can be considered as the framework evolves:
API automation integration.
CI/CD pipeline integration using GitHub Actions.
Environment-based configuration.
Enhanced failure screenshots and video attachments.
Advanced test data management.
Test execution parallelization.
Improved AI-assisted test scenario generation.
Author
Aniket Karkade
QA Automation Engineer
Technical Skills: Playwright | TypeScript | Selenium | API Testing | Cucumber BDD
GitHub: https://github.com/AnikettKQA
This project is developed for learning, demonstrating, and showcasing modern end-to-end test automation practices.
 
 