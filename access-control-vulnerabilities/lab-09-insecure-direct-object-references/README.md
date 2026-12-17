# Lab: Insecure direct object references

## Lab Description

This lab stores user chat logs directly on the server's file system and retrieves them using static URLs.

**Objective:** Find the password for the user `carlos` by accessing his chat log, then log in to his account.

## Step 1 – Inspecting the Application

Started the lab and accessed the application through the provided lab URL.

Inspected the homepage and its visible navigation elements to identify the application's available features.

**Screenshot:**

![Lab Homepage](images/01_lab_homepage.png)

## Step 2 – Inspecting the Live Chat Page

Navigated to the Live Chat page and inspected its HTML source code.

The following elements were identified:

- `chat-area`: An HTML table intended to display chat messages.
- `chat.js`: JavaScript file responsible for chat functionality.
- `viewTranscript.js`: JavaScript file responsible for generating and viewing chat transcripts.
- `viewTranscript('/download-transcript')`: A function call that specifies the transcript endpoint.

**Screenshot:**

![Live Chat Source](images/02_chat_interface.png)

## Step 3 – Analyzing the Transcript Function

Inspected the `viewTranscript.js` source code.

The JavaScript performs the following operations:

1. A **View transcript** button.
2. Collects chat messages from the `chat-area` element.
3. Combines the messages into a transcript.
4. Sends the transcript to `/download-transcript` using an HTTP POST request.
5. Navigates to `xhr.responseURL` after the request completes.

This revealed how the application generates and retrieves chat transcripts. The exact transcript URL and its access-control behavior still need to be investigated.

**Screenshot:**

![Transcript JavaScript](images/03_view_transcript_js.png)


## Step 4 – Identifying the Transcript File URL

Intercepted the transcript generation request using Burp Suite Proxy.

The application sent a POST request to `/download-transcript` containing the chat history in the `transcript` form parameter.

The server responded with:

```http
HTTP/2 302 Found
Location: /download-transcript/4.txt
```

The `Location` header revealed the static URL of the generated transcript file:

`/download-transcript/4.txt`

This indicates that the application stores generated chat transcripts as accessible files under the `/download-transcript/` path.

**Screenshot:**

![Transcript Response](images/04_transcript_response.png)


## Step 5 – Inspecting the Generated Transcript

Accessed the generated transcript file at:

`/download-transcript/4.txt`

The downloaded file contained the following chat history:

```text
CONNECTED: -- Now chatting with Hal Pline --
Hal Pline: [Chat message]
```

This confirmed that the server stores chat transcripts as individual text files and makes them accessible through static URLs.

The next step is to investigate whether other users' transcript files can be accessed without proper authorization.


## Step 6 – Accessing the Transcript Through a Direct HTTP Request

Sent a GET request to the generated transcript URL using Burp Suite Repeater:

`GET /download-transcript/4.txt`

The server returned:

```http
HTTP/2 200 OK
Content-Type: text/plain; charset=utf-8
Content-Disposition: attachment; filename="4.txt"
```

The response body contained the complete chat transcript.

This confirmed that the transcript could be retrieved directly through its static URL without interacting with the chat interface.

However, access to another user's transcript has not yet been verified.

**Screenshot:**

![Direct Transcript Access](images/05_direct_transcript_access.png)


### Step 7: Accessing Another User's Transcript

After identifying the transcript URL pattern, I modified the file identifier from `4.txt` to `1.txt` and sent the request using Burp Suite Repeater.

```http
GET /download-transcript/1.txt HTTP/2
Host: <LAB-HOST>
Cookie: session=[REDACTED]
```

The server returned `200 OK` and disclosed a different chat transcript. This transcript contained sensitive information, including the password for the user Carlos.

This confirmed an **Insecure Direct Object Reference (IDOR)** vulnerability: changing the transcript identifier allowed access to another user's private chat data without proper authorization checks.

**Screenshot:**

![Accessing another user's transcript](images/06_idor_transcript_access.png)


### Step 8: Logging in as Carlos

After obtaining Carlos's password from the exposed chat transcript, I logged out of my account and navigated to the login page.

I entered Carlos's username and the password discovered in the transcript.

The login was successful, and the lab was marked as **Solved**.

**Screenshot:**

![Lab successfully solved](images/07_lab_solved.png)

### Conclusion

This lab demonstrated an **Insecure Direct Object Reference (IDOR)** vulnerability caused by missing authorization checks when accessing chat transcripts.

The application allowed authenticated users to access other users' private chat records by modifying predictable transcript identifiers in the URL.

The exposed transcript contained sensitive information, including Carlos's password, which enabled account takeover.

**Impact:**
- Unauthorized access to private chat transcripts.
- Exposure of sensitive user information and credentials.
- Potential account compromise.

**Recommended Mitigations:**
- Enforce server-side authorization checks for every transcript request.
- Verify that the requested transcript belongs to the authenticated user.
- Avoid exposing sensitive credentials in chat logs.
- Do not rely on unpredictable identifiers as a replacement for proper access control.
- Store sensitive files securely and restrict direct access to them.

