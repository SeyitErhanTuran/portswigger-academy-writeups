# Lab: User ID controlled by request parameter

## Lab Description

This lab contains a horizontal privilege escalation vulnerability on the user account page.

The objective is to obtain the API key belonging to the user `carlos` and submit it as the solution.

The application provides the following credentials:

- **Username:** `wiener`
- **Password:** `peter`


## Step 1 — Access the Target Application

1. Open the lab using the **Access the lab** button on PortSwigger Web Security Academy.
2. Navigate to the target application's homepage.
3. Observe the available functionality before performing further analysis.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Log In to the Application

1. Navigate to the application's login page.
2. Log in using the provided credentials:
   - **Username:** `wiener`
   - **Password:** `peter`
3. After successful authentication, navigate to the **My account** page.
4. Observe the account information displayed by the application.

![User Account Page](images/02_user_account.png)


## Step 3 — Capture and Analyze the My Account Request

1. Open Burp Suite and navigate to **Proxy → HTTP history**.
2. Locate the following request:

   `GET /my-account?id=wiener`

3. Send the request to **Repeater**.
4. Send the request without modifying it.
5. Inspect the HTTP response.

**Finding:**

- The server returns the account information for `wiener`.
- The response contains the user's API key directly in the HTML body.
- The `id` parameter appears to determine which user's account information is displayed.

![My Account Request and Response](images/03_my_account_request.png)


## Step 4 — Exploit the User ID Parameter

1. In Burp Suite Repeater, modify the request parameter from `id=wiener` to `id=carlos`.
2. Keep the original session cookie unchanged.
3. Send the modified request.
4. Inspect the HTTP response.

**Finding:**

- The server returns `HTTP/2 200 OK`.
- The response identifies the account owner as `carlos`.
- Carlos's API key is included in the response body.
- The request was authenticated using Wiener's session cookie, but the application returned another user's account information.

**Vulnerability Analysis:**

The application trusts the user-controlled `id` parameter without properly verifying whether the authenticated user is authorized to access the requested account.

This results in an **Insecure Direct Object Reference (IDOR)** vulnerability and enables **horizontal privilege escalation**.

![Carlos Account Information](images/04_carlos_account_access.png)


## Step 5 — Submit the API Key

1. Copy the API key obtained from Carlos's account page.
2. Return to the PortSwigger lab page.
3. Click the **Submit solution** button.
4. Enter Carlos's API key and submit it.
5. Verify that the lab status changes to **Solved**.

**Result:**

The application accepted Carlos's API key and marked the lab as solved.

![Lab Solved](images/05_lab_solved.png)

---

## Conclusion

This lab demonstrated an **IDOR (Insecure Direct Object Reference)** vulnerability caused by insufficient server-side authorization checks.

By modifying the `id` parameter in the `/my-account` endpoint from `wiener` to `carlos`, it was possible to access another user's account information and retrieve their API key without changing the authenticated session.

**Key Takeaways:**

- User-controlled identifiers must not be trusted for authorization decisions.
- Authentication and authorization are separate security mechanisms.
- Applications must verify account ownership on the server side for every sensitive resource request.
- IDOR vulnerabilities can lead to unauthorized data exposure and horizontal privilege escalation.

**Recommended Mitigations:**

- Enforce server-side authorization checks on every account-related request.
- Verify that the authenticated user is authorized to access the requested resource.
- Avoid relying solely on