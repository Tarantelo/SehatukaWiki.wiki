## Introduction
This page aims to document the backend Rails app integration with [Twilio](https://www.twilio.com/). 

## What is Twilio
Twilio is a service that grants us the capabilities to communicate with our users over various channels e.g. WhatsApp, Facebook Messenger, etc. We can leverage these capabilities to send or receive messages over any of those channels, and allow us to interact with our users.

## Usage
Our use case here is to notify users of certain events, to either make the users aware or to nudge them to do a specific action. For now, we are using it to notify patients over WhatsApp that they have been invited, by their doctor, to join our platform.

## SetUp
Let's break down what we need to use this service.

### Twilio Console
1. Signup to Twilio, we'll need to provide information about the nature of our business
2. Choose the channel you want to communicate over, we went with WhatsApp.
3. Provide business accounts for the channel you chose. Since Twilio only eases and streamlines communication over the channel, we will have to provide a Facebook business profile and a WhatsApp business account. Each of those requires a signup process that is outside the scope of this document.
4. Create a WhatsApp sender to send messages over.
5. Add templates for the messages you are sending. WhatsApp requires that you provide a template of the messages you'll send the user to make it hard to spam their clients. This template needs to be approved by them.

Templates can include slots to inject user-related information into the message we are sending. These slots have to be pointed out with a slot number inside double curlys e.g. "Hello! Dr. {{1}} has invited you on {{2}} to share your data with them."

### Rails 
1. Use a ruby package to integrate with Twilio
2. Add the required environment variable, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, and `TWILIO_SENDER_ID`. The first 2 can be found on the Twilio console and the last one is our business account WhatsApp number.
3. Use an approved template to continue on our example we send "Hello! Dr. <DOCTOR NAME> has invited you on <LINK TO APP STORE> to share your data with them."



## Debugging and Monitoring

We can access the logs of all messages sent and received to help us debug and monitor them. You can find the logs here on the console as well, in the `logs` list under the `monitor` tab [here](https://console.twilio.com/us1/monitor/logs/sms)