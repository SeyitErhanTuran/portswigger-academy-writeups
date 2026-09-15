# Lab: DOM XSS in innerHTML sink using source location.search

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability in the search blog functionality. It uses an innerHTML assignment, which changes the HTML contents of a div element, using data from location.search.

To solve this lab, perform a cross-site scripting attack that calls the alert function.

---

## Step 1 — Inspect Source Code & Identify Source and Sink

Navigate to the main page of the lab and enter a basic string such as test123 into the search box.

Inspect the page source (Ctrl+U or F12 Developer Tools) to analyze how client-side JavaScript handles the search query input.

The search functionality relies on the following script:

function doSearchQuery(location) {
    var query = (new URLSearchParams(location.search)).get('search');
    if (query) {
        document.getElementById('searchMessage').innerHTML = query;
    }
}
doSearchQuery(window.location);

Vulnerability Analysis:
* Source: location.search (retrieved via URLSearchParams from the search URL query parameter).
* Sink: element.innerHTML assignment targeting the searchMessage element.
* Mechanism: User input is directly assigned to the innerHTML property of an element without HTML encoding or sanitization.

![Source code analysis](images/01_source_code_analysis.png)

---

## Step 2 — Exploit DOM-based XSS via innerHTML Sink

Standard script tags are not executed when inserted via innerHTML in modern browsers. To bypass this restriction, an HTML element with an inline event handler must be injected.

Submit the following payload into the search box:

`<img src="x" onerror="alert(1)">`

When the payload is assigned to innerHTML, the browser attempts to render the img element. Because the source URL is invalid (x), the error event is triggered immediately, executing the inline onerror JavaScript payload and invoking alert(1).

![DOM XSS exploit](images/02_dom_xss_exploit.png)