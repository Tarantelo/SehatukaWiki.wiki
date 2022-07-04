## Introduction
This page aims to document the backend Rails app integration with [SendGrid](https://sendgrid.com/). 

## What is SendGrid
SendGrid is an email service that we will be using to send emails to our users. It allows creating templates for the emails we send, to decouple that from the application code.

## Usage
Our use case here is to notify doctors that aren't subscribed to our platform that a patient has shared their data with them. As well as completing the One Time Password (OTP) flow for a more secure way of viewing the sharing patient data.

## SetUp
Let's break down what we need to do to use this service.

### SendGrid Console
1. Signup for SendGrid
2. Create templates for the emails. The templates can receive any argument and render it by name in the template given that is wrapped inside curlys e.g. `{{link}}`

### Rails 
1. Use a ruby package to integrate with SendGrid
2. Use the package and and `API_KEY` to send an email
3. Use the ID of the template you created on the console
4. Add any arguments the template needs
5. Send the email

## Monitoring

We can find statistics about the emails sent to users, the paid tier has more fine-grained numbers and tools.