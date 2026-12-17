# Lab: User ID controlled by request parameter with data leakage in redirect

## Lab Description

This lab contains an access control vulnerability that causes sensitive information to be exposed in the body of an HTTP redirect response.

The objective is to obtain the API key belonging to `carlos` and submit it as the solution.

The application provides the following credentials:

- **Username:** `wiener`
- **Password:** `peter`

---

## Step 1 — Access the Target Application

1. Open the lab using the **Access the lab** button on PortSwigger Web Security Academy.
2. Navigate to the target application's homepage.
3. Inspect the available content and navigation links.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Log In to the Application

1. Navigate to the **My account** page.
2. Log in using the provided credentials:
   - **Username:** `wiener`
   - **Password:** `peter`
3. After logging in, inspect the account page URL.

The account page uses the `id` query parameter to identify the requested user.

```http
/my-account?id=wiener
```

![User Account](images/02_user_account.png)


## Step 3 — Intercept and Analyze the HTTP Request

1. Intercept the account page request using Burp Suite.
2. Send the request to **Repeater**.
3. Inspect the request and the server response.

The captured request was:

```http
GET /my-account?id=wiener HTTP/2
Host: <lab-host>
Cookie: session=[REDACTED]
```

The server returned `HTTP/2 200 OK` and displayed the account information for `wiener`, including his API key.

At this stage, the response contained the account page directly rather than a redirect response.

![Burp Repeater Response](images/03_initial_account_response.png)


## Step 4 — Identify Sensitive Data Leakage in the Redirect Response

1. In Burp Repeater, modify the `id` parameter from `wiener` to `carlos`.
2. Send the modified request.
3. Inspect the complete HTTP response, including its headers and body.

```http
GET /my-account?id=carlos HTTP/2
```

The server returned:

```http
HTTP/2 302 Found
Location: /login
Content-Type: text/html; charset=utf-8
```

Although the server redirected the request to `/login`, the response body still contained Carlos's account information, including his API key.

This demonstrates that sensitive information was disclosed in the body of a redirect response.

**Security Finding:** The application exposed another user's API key despite returning an HTTP redirect response.

![Sensitive Data in Redirect Response](images/04_redirect_data_leakage.png)

*Note: Sensitive values, session cookies, and CSRF tokens have been redacted from the documentation.*


## Step 5 — Submit the Retrieved API Key

1. Copy the API key belonging to `carlos` from the HTTP redirect response body in Burp Repeater.
2. Return to the PortSwigger lab page.
3. Click the **Submit solution** button.
4. Paste the retrieved API key into the submission field.
5. Submit the key to complete the lab.

The application accepted the API key and confirmed that the lab was successfully solved.

![Lab Solved](images/05_lab_solved.png)


## Conclusion

The lab was successfully solved by exploiting an access control vulnerability involving a user-controlled ID parameter.

By changing the `id` parameter from `wiener` to `carlos`, the application returned an HTTP `302 Found` response with a `Location: /login` header. However, the response body still contained Carlos's account information and API key.

This demonstrated that sensitive information can be exposed even when an application attempts to redirect an unauthorized request.

### Key Takeaways

- User-controlled identifiers must be validated against server-side authorization rules.
- HTTP redirect responses can contain sensitive information in their response bodies.
- A `302 Found` status code does not guarantee that access to protected data has been prevented.
- Security testing should include inspecting the complete HTTP response, including redirect response bodies.

### Vulnerability Classification

- **Primary vulnerability:** Broken Access Control
- **Related vulnerability:** IDOR (Insecure Direct Object Reference)
- **Impact:** Sensitive Information Disclosure
- **Affected parameter:** `id`