The application has a miniature alert system, which captures and views messages dispatched through document events (see `components/Alerts`).

There are currently two implementations of the alert system, `components/Success` and `components/Errors`, which are dispatched through `success` and `error` custom document events, respectively. For example, you can show a success message through the alert system using the following line of code:

`document.dispatchEvent(new CustomEvent("success", { detail: ["The task succeeded!"] }));`

Similarly, you can show an error message using the below:

`document.dispatchEvent(new CustomEvent("error", { detail: errorsArray }));`