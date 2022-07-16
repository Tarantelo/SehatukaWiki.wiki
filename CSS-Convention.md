This application has its own basic CSS convention, which follows the below rules:
* All class names are dash cased
* Components are named with their plain names. For example, a form button would be named `submit-button`
* The application uses `.scss` files for styling and utilizes nesting classes to differentiate components from other components. For example, the `submit-button` inside the login form would be styled with `.login-form .submit-button {...}`, which would differentiate it from the submit button inside the OTP form, `.otp-form .submit-button {...}`
* The following file illustrates an example of how to follow the CSS convention:
`.alerts.errors {`
  `background-color: #f8d7da;`
  `color: $color;`
  `.dismiss-button {`
    `color: $color;`
    `border-color: $color;`
    `&:focus {`
      `background-color: #ecc;`
    `}`
  `}`
`}`

