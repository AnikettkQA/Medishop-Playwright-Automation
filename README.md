MediShop Test Automation Framework
Overview
UI test automation framework for the MediShop web application, built using Playwright, TypeScript, Cucumber BDD, and Page Object Model (POM).
The framework supports maintainable, reusable, and data-driven automated testing.
Application Under Test
https://www.way2automation.com/MediShopWebApp/login.html?redirect=orders.html
Technology Stack
Playwright
TypeScript
Cucumber BDD
Page Object Model (POM)
JSON-based test data
Node.js
HTML test reporting
Automation Coverage
Login with valid and invalid credentials
Product search and validation
Add and remove products from cart
Checkout workflow
Data-driven test execution
Project Structure
features/ – Cucumber feature files
pages/ – Page Object classes
stepDefinitions/ – Cucumber step definitions
testdata/ – JSON test data
utils/ – Fixtures and hooks
generative-ai/ – Scenario generation utilities
Setup and Execution
Prerequisites
Node.js (LTS)
npm
Git
Installation
Clone the repository.
Install dependencies: npm install
Install Playwright browsers: npx playwright install
Execute Tests
Run all Cucumber tests: npm test
Run tagged headed scenarios: npm run test:headed
Generate Allure Report
npm run report:allure
Reporting
The framework supports test execution reports. Generated reports and test artifacts should not be committed to the repository.
Notes
Never commit credentials, tokens, or confidential information.
Keep test data separate from automation logic.
Maintain reusable page objects and step definitions.
 
Sign in — MediShop by Way2Automation
Sign in to the MediShop practice portal.
 