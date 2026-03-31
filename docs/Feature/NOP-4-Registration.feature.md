# NOP-4 Registration Feature

Story reference: NOP-4

Feature: Customer registration from storefront
  In order to use customer account features
  As a first-time storefront visitor
  I want to register a new customer account successfully

## Scope

- Public storefront registration page
- New account creation using a unique email address
- Validation for mandatory fields, email format, password confirmation, and duplicate email

## Test Data Notes

- Use a unique email address for successful registration scenarios.
- Use an already-registered email address for duplicate account scenarios.
- Replace sample emails with environment-safe values during execution.

## Scenarios

### TC01 - Successful registration with valid mandatory details

```gherkin
Scenario: Register a new customer with valid details
  Given the user is not signed in
  And the user is on the registration page
  When the user enters valid mandatory registration details
  And the user enters a unique email address
  And the user enters matching valid password and confirm password values
  And the user submits the registration form
  Then the account is created successfully
  And a registration success confirmation is displayed
```

### TC02 - Registration blocked when mandatory fields are blank

```gherkin
Scenario: Submit registration form with mandatory fields left blank
  Given the user is not signed in
  And the user is on the registration page
  When the user leaves one or more mandatory fields blank
  And the user submits the registration form
  Then the registration is not submitted
  And validation messages are displayed for each missing mandatory field
```

### TC03 - Registration blocked for invalid email format

```gherkin
Scenario: Submit registration form with invalid email format
  Given the user is not signed in
  And the user is on the registration page
  When the user enters all other mandatory registration details correctly
  And the user enters an invalid email format
  And the user submits the registration form
  Then the registration is not submitted
  And the email field shows a validation error
```

### TC04 - Registration blocked when password confirmation does not match

```gherkin
Scenario: Submit registration form with mismatched password and confirm password
  Given the user is not signed in
  And the user is on the registration page
  When the user enters valid mandatory registration details
  And the user enters a unique email address
  And the user enters a valid password
  And the user enters a different confirm password value
  And the user submits the registration form
  Then the registration is not submitted
  And the password confirmation validation error is displayed
```

### TC05 - Registration blocked for duplicate email address

```gherkin
Scenario: Submit registration form with an existing email address
  Given an existing customer account already uses the target email address
  And the user is not signed in
  And the user is on the registration page
  When the user enters valid mandatory registration details
  And the user enters the existing email address
  And the user enters matching valid password and confirm password values
  And the user submits the registration form
  Then the registration is not submitted
  And the user is informed that the email address already exists
```

### TC06 - Edge case: Successful registration with optional fields left empty

```gherkin
Scenario: Register successfully without completing optional fields
  Given the user is not signed in
  And the user is on the registration page
  When the user enters only the mandatory registration details
  And the user enters a unique email address
  And the user enters matching valid password and confirm password values
  And the user leaves optional fields empty
  And the user submits the registration form
  Then the account is created successfully
  And a registration success confirmation is displayed
```

## Exclusions

- Login after registration
- Forgot password flow
- Email inbox verification outside the UI
- Admin-side customer maintenance