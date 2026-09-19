# Lab: DOM XSS in jQuery selector sink using a hashchange event

## Lab Description

This lab contains a DOM-based cross-site scripting vulnerability on the home page. It uses jQuery's $() selector function to auto-scroll to a given post, whose title is passed via the location.hash property.

To solve the lab, deliver an exploit to the victim that calls the print() function in their browser.

---

## Step 1 — Inspect Source Code & Identify Source and Sink

Navigate to the home page of the lab.

Inspect the page source code (Ctrl+U or F12 Developer Tools) to analyze how JavaScript handles the hashchange event.

The home page contains the following script:

`$(window).on('hashchange', function() {
    var element = $(location.hash);
    if (element.length) {
        element[0].scrollIntoView();
    }
});`

Vulnerability Analysis:
* Source: location.hash (the URL fragment identifier following the # symbol).
* Sink: jQuery $() selector function.
* Mechanism: When the URL hash changes, the application passes location.hash directly into $(), attempting to select an element to scroll to. Older versions of jQuery parse HTML strings passed into $() and instantiate them as DOM elements, executing inline JavaScript code.

![Source code analysis](images/01_source_code_analysis.png)

---

## Step 2 — Exploit DOM-based XSS via Exploit Server Delivery

Because the vulnerability requires a hashchange event to trigger, an attacker must deliver a payload that dynamically modifies the URL hash after the target page has loaded.

Navigate to the Exploit Server provided by the lab.

Place the following iframe payload into the Body section of the exploit server:

`<iframe src="YOUR-LAB-URL/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>`

Note: Replace YOUR-LAB-URL with your specific lab instance URL (e.g., https://YOUR-LAB-ID.web-security-academy.net/).

How the Exploit Works:
1. The iframe loads the lab home page with an empty hash (#).
2. Once loaded, the onload handler appends the XSS payload `(<img src=x onerror=print()>)` to the iframe's src attribute URL.
3. Updating the URL hash triggers the hashchange event listener inside the lab application.
4. The application passes the new location.hash directly into jQuery's $() function.
5. jQuery parses the injected HTML payload, attempts to load the invalid image src (x), triggers the onerror handler, and executes print().

Click Deliver exploit to victim.

The automated victim bot visits the malicious page, triggering the print() execution and solving the lab.

![DOM XSS exploit](images/02_dom_xss_exploit.png)