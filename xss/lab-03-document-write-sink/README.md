# Lab: DOM XSS in document.write sink using source location.search

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability in the search query tracking functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search, which you can control using the website URL.

To solve this lab, perform a cross-site scripting attack that calls the alert function.

---

## Step 1 — Inspect Source Code & Identify Source and Sink

Navigate to the main page of the lab and enter a basic string such as test123 into the search box.

Inspect the page source (Ctrl+U or F12 Developer Tools) to analyze how client-side JavaScript handles the input.

The search tracking functionality relies on the following script:

function trackSearch(query) {
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+query+'">');
}
var query = (new URLSearchParams(window.location.search)).get('search');
if (query) {
    trackSearch(query);
}

Vulnerability Analysis:
* Source: location.search (retrieved via URLSearchParams from the search query parameter).
* Sink: document.write() inside trackSearch().
* Mechanism: Input is placed directly into the src attribute of an img element without encoding.

![Source code analysis](images/01_source_code_analysis.png)

---

## Step 2 — Exploit DOM-based XSS via Attribute Breakout

Since the input query is placed inside the src attribute of an img tag within document.write(), the attribute structure can be broken using a double quote.

Submit the following payload in the search box:

`" onload="alert(1)`

Alternatively, closing the tag entirely also triggers execution:

`"><script>alert(1)</script>`

When the page renders, document.write() writes the broken img element into the DOM:

`<img src="/resources/images/tracker.gif?searchTerms=" onload="alert(1)">`

The image loads, triggering the inline onload event listener and executing the alert(1) function, which solves the lab.

![DOM XSS exploit](images/02_dom_xss_exploit.png)