# User Registration Form

A JavaScript form validation project that checks user input and shows registered users as cards. This was built for a JavaScript assignment: the HTML and CSS were provided, and the task was to write the JavaScript.

**Live Demo:** [https://registrationform.vercel.app/]

## Features

- Validates all fields and shows an error message below each one
- Checks password rules without using Regex
- Creates a card for each registered user without refreshing the page
- Does not display passwords in the cards
- Delete button and serial number for each user
- Message when no users are registered
- Blocks duplicate email addresses

## Validation Rules

| Field | Rule |
|---|---|
| Full Name | At least 3 characters |
| Age | Whole number from 18 to 100 |
| Gender | Must be selected |
| Email | Must contain `@` and `.` |
| Address | At least 10 characters |
| Password | At least 8 characters, with an uppercase letter, a lowercase letter and a number |
| Confirm Password | Must match the password |

## Built With

- HTML
- CSS
- JavaScript (DOM manipulation, events, array methods)

## How to Run

1. Download or clone this repository
2. Open `index.html` in a browser

## What I Learned

- Handling form submission with `preventDefault()`
- Writing a separate function for each validation
- Creating and removing elements with DOM methods

## Limitations and Future Improvements

- Users are lost on page refresh (plan: save with `localStorage`)
- Email check is basic
- Add a "Clear All" button
