# Lab: DOM XSS in jQuery anchor href attribute sink using location.search source

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability in the submit feedback page. It uses the jQuery library's $ selector function to find an anchor element, and changes its href attribute using data from location.search.

To solve this lab, make the "back" link alert document.cookie.

---

## Step 1 — Inspect Source Code & Identify Source and Sink

Navigate to the Submit feedback page of the lab.

Inspect the page source code (Ctrl+U or F12 Developer Tools) to analyze how the client-side JavaScript handles the returnPath query parameter.

The feedback page contains the following jQuery script:

`$(function() {
    $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnPath'));
});`

Vulnerability Analysis:
* Source: location.search (retrieved via URLSearchParams from the returnPath parameter in the URL).
* Sink: jQuery attr() method modifying the href attribute of the #backLink anchor (<a>) element.
* Mechanism: The returnPath value is assigned directly to the href attribute of an anchor tag without sanitization or URL scheme validation.

![Source code analysis](images/01_source_code_analysis.png)

---

## Step 2 — Exploit DOM-based XSS via Pseudo-Protocol Injection

Since user input from returnPath is placed directly into an anchor href attribute, the javascript: pseudo-protocol can be injected to execute arbitrary script upon user interaction.

Append the payload to the URL as the returnPath parameter or navigate directly to the crafted URL:

/feedback?returnPath=javascript:alert(document.cookie)

Click the "Back" link on the feedback page.

The browser interprets the javascript: URI scheme inside the href attribute and executes alert(document.cookie), which solves the lab.

![DOM XSS exploit](images/02_dom_xss_exploit.png)