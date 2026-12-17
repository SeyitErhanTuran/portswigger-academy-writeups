# Lab: User ID controlled by request parameter with password disclosure

## Lab Description

This lab contains an access control vulnerability that allows sensitive password information to be disclosed through a user-controlled ID parameter.

The objective is to retrieve the administrator's password, log in to the administrator account, and delete the user `carlos`.

The application provides the following credentials:

- **Username:** `wiener`
- **Password:** `peter`


## Step 1 — Access the Target Application

1. Start the lab using PortSwigger Web Security Academy.
2. Click the **Access the lab** button.
3. Navigate to the target application's homepage.
4. Inspect the available content and navigation links.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Log In to the Application

1. Navigate to the **My account** page.
2. Log in using the provided credentials:
   - **Username:** `wiener`
   - **Password:** `peter`
3. After logging in, inspect the account page URL and available account settings.

The account page URL contains the following parameter:

```http
/my-account?id=wiener
```

The account page provides two account management sections:

- **Update email**
- **Update password**

The password section will be examined to determine how the application handles and stores the current user's password in the page response.

![User Account](images/02_user_account.png)


## Step 3 — Inspect the Account Page Response

1. Intercept the `GET /my-account?id=wiener` request using Burp Suite.
2. Send the request to Repeater.
3. Send the request and inspect the HTML response body.
4. Locate the password input field.

The response contained the following HTML element:

```html
<input required type=password name=password value='peter'/>
```

The password was included directly in the HTML response through the `value` attribute.

Although the input uses `type="password"` to mask the characters in the browser, the actual password remains readable in the response source.

**Security Finding:** The application exposes the current user's password in the HTML response instead of securely handling password information.

![Password Disclosure](images/03_password_in_response.png)


## Step 4 — Retrieve the Administrator's Password

1. In Burp Repeater, modify the `id` parameter from `wiener` to `administrator`.
2. Send the modified request.
3. Inspect the HTML response body.
4. Locate the password input field.

The server returned `HTTP/2 200 OK` and displayed the administrator's account information.

The password was exposed in the HTML response through the input field's `value` attribute.

**Security Finding:** By modifying the user ID parameter, it was possible to retrieve the administrator's password without authenticating as the administrator.

![Administrator Password Disclosure](images/04_administrator_password.png)


## Step 5 — Log In as Administrator

1. Navigate to the login page.
2. Log out of the `wiener` account.
3. Log in using the administrator credentials retrieved from the previous step.
4. Navigate to the `/admin` endpoint.

After successfully authenticating as the administrator, the admin panel became accessible.

![Administrator Panel](images/05_admin_panel.png)


## Step 6 — Delete the User Carlos

1. Locate `carlos` in the administrator panel.
2. Click the **Delete** button next to the user.
3. Verify that the user has been successfully removed.

The `carlos` account was deleted using the administrator's privileges.

![Carlos Deleted](images/06_carlos_deleted.png)


## Conclusion

The lab was successfully solved by exploiting an IDOR vulnerability in the account page.

By modifying the `id` parameter from `wiener` to `administrator`, it was possible to access the administrator's account page and retrieve the password exposed in the HTML response.

Although the password input used `type="password"`, the actual password was stored in the HTML `value` attribute and could be read directly from the server response.

Using the retrieved password, I authenticated as the administrator, accessed the admin panel, and successfully deleted the user `carlos`.

### Key Takeaways

- User-controlled identifiers must be protected by server-side authorization checks.
- HTML input masking does not protect sensitive values from being exposed in the source code or HTTP response.
- Passwords must never be returned to clients in account page responses.
- IDOR vulnerabilities can lead to account compromise and privilege escalation when sensitive credentials are exposed.

### Vulnerability Classification

- **Primary vulnerability:** Broken Access Control
- **Related vulnerability:** IDOR (Insecure Direct Object Reference)
- **Additional issue:** Sensitive Information Disclosure
- **Impact:** Administrator Account Compromise and Privilege Escalation
- **Affected parameter:** `id`