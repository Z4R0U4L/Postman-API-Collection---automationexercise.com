# Postman API Collection - Automation Exercise

This repository contains a Postman collection to interact with the **AutomationExercise.com** API, including tests for user management and product-related operations.

### Files Included

- **collection.json**: The Postman collection file for testing the **Automation Exercise API**.
- **environment.json**: The Postman environment file for **Automation Exercise** API testing.
- **API test practice-2026-02-14-14-18-16-488-0.html**: HTML file containing the results of the Newman test runs for the Automation Exercise API requests.

## Available API Requests

This repository includes Postman collections for testing the **Automation Exercise API**, with the following requests:

### Product-Related Tests:
1. **GET All Products List**: Fetches a list of all products.
2. **POST All Products List**: Adds products to the list.
3. **GET All Brands List**: Fetches a list of all available brands.
4. **PUT All Brands List**: Updates the brands list.
5. **POST To Search Product**: Searches for a product.
6. **POST To Search Product without `search_product` parameter**: Tests how the API handles missing parameters.

### User Authentication and Management:
1. **POST To Verify Login with invalid details**: Tests the login functionality with incorrect details.
2. **POST To Verify Login without email parameter**: Tests the login functionality without the email parameter.
3. **DELETE To Verify Login**: Verifies login deletion.
4. **POST To Create/Register User Account**: Registers a new user account.
5. **POST To Verify Login with valid details**: Verifies login with correct credentials.
6. **PUT To Update User Account**: Updates an existing user account.
7. **GET User Account Detail by Email**: Fetches user account details by email.
8. **DELETE To Delete User Account**: Deletes an existing user account.

### Newman Test Results
The HTML file (`API test practice-2026-02-14-14-18-16-488-0.html`) contains the results from running these API tests using **Newman** (Postman’s command-line tool). It provides a detailed report of the test execution.

## How to Use

### 1. Import the Collection:
- Open Postman and click on **Import** in the top-left corner.
- Choose **Upload Files** and select the `collection.json` file from this repository.
- Import the environment file (`environment.json`) as well to configure the necessary variables.

### 2. Running the Tests with Newman:
- If you prefer to run tests using **Newman**, use the `collection.json` and `environment.json` files along with Newman.
- The `.html` file contains the detailed test results and can be opened in any browser.
