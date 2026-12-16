# Lab: User role controlled by request parameter

## Lab Description

This lab has an admin panel at `/admin`, which identifies administrators using a forgeable cookie.

To solve the lab, access the admin panel and use it to delete the user `carlos`.

The application provides the following credentials:

- **Username:** `wiener`
- **Password:** `peter`


## Step 1 — Access the Target Application

1. Open the lab using the **Access the lab** button on PortSwigger Web Security Academy.
2. Navigate to the target application's homepage.
3. Observe the application and identify its accessible functionality before performing further analysis.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Log In to the Application

1. Navigate to the application's **My account** or **Login** page.
2. Enter the provided credentials:
   - **Username:** `wiener`
   - **Password:** `peter`
3. Submit the login form.
4. Verify that the application successfully authenticates the user and opens the account page.

![User Login](images/02_user_login.png)

![User Login](images/02a_user_login.png)


## Step 3 — Inspect the Session Cookie

1. Open Burp Suite and navigate to **Proxy → HTTP history**.
2. Locate the login request sent to the `/login` endpoint.
3. Send the request to **Repeater** for further inspection.
4. Examine the `Cookie` header in the request.
5. Identify the `Admin` cookie parameter and inspect its current value.

The request contains the following cookie structure:

```http
Cookie: Admin=false; session=[REDACTED]
```

**Finding:**

The application uses an `Admin` cookie parameter to represent the user's administrative role. Its value is set to `false` for the `wiener` account.

This suggests that the application may rely on a client-controlled cookie to determine administrative privileges.

![Session Cookie Analysis](images/03_session_cookie_analysis.png)


## Step 4 — Bypass User Role Control

1. Locate an authenticated request to the `/my-account` endpoint in Burp Suite.
2. Send the request to **Repeater**.
3. Change the request path to `/admin`.
4. Modify the `Admin` cookie value from `false` to `true`.
5. Keep the existing session cookie unchanged.
6. Send the modified request and inspect the server response.

The modified request contains the following changes:

```http
GET /admin HTTP/2
Host: your-lab-domain
Cookie: Admin=true; session=[REDACTED]
```

**Finding:**

The server responds with `HTTP/2 200 OK` and displays the administrative panel without requiring additional authentication.

The response contains the user list, including `wiener` and `carlos`, along with their respective Delete links.

This confirms that the application trusts the client-controlled `Admin` cookie to determine administrative privileges. By changing its value from `false` to `true`, a regular user can gain unauthorized access to the admin panel.

![Admin Panel Access](images/04_admin_panel_access.png)


## Step 5 — Delete the User `carlos`

1. Locate the Delete link associated with the `carlos` account in the administrative panel.
2. Identify the corresponding request:
   `/admin/delete?username=carlos`
3. Send the request using Burp Suite Repeater with the modified `Admin=true` cookie.
4. Verify the server response.

The deletion request returns the following HTTP response:

```http
HTTP/2 302 Found
Location: /admin
```

**Result:**

The server processes the deletion request and redirects the client to the administrative panel.

The `carlos` account was successfully deleted, and PortSwigger Web Security Academy marked the lab as solved.

![Lab Completed](images/05_lab_completed.png)

![Lab Completed](images/05a_lab_completed.png)


## Conclusion

This lab demonstrates a broken access control vulnerability caused by trusting a client-controlled cookie to determine user privileges.

The application used the `Admin` cookie parameter to identify administrators. By changing its value from `false` to `true`, a regular authenticated user could access the administrative panel without proper authorization.

This allowed unauthorized access to administrative functionality and enabled the deletion of the `carlos` account.

The vulnerability could be prevented by implementing proper server-side authorization checks instead of relying on client-controlled values to determine user roles.