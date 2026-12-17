# Lab: User role can be modified in user profile

## Lab Description

This lab has an admin panel at `/admin`. It is only accessible to logged-in users with a `roleid` of `2`.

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

1. Navigate to the application's **Login** page.
2. Log in using the provided credentials:
   - **Username:** `wiener`
   - **Password:** `peter`
3. After successful authentication, navigate to the **My account** page.
4. Observe the available account information and profile settings.

![User Login and Account Page](images/02_user_login.png)

![User Login and Account Page](images/02a_user_login.png)


## Step 3 — Capture the Profile Update Request

1. Open Burp Suite and navigate to **Proxy → HTTP history**.
2. Return to the **My account** page in the browser.
3. Enter a different email address in the email update field.
4. Click the **Update email** button while Burp Suite is intercepting requests.
5. Identify the profile update request in HTTP history.

**Request Details:**

- **HTTP Method:** `POST`
- **Endpoint:** `/my-account/change-email`
- **Content-Type:** `text/plain;charset=UTF-8`
- **Request Body:** JSON

```json
{
  "email": "test@normal-user.net"
}
```

6. Send the captured request to **Burp Repeater** for further inspection.
7. Drop the original intercepted request to prevent it from being processed through the browser.

![Profile Update Request](images/03_profile_update_request.png)


## Step 4 — Analyze the Profile Update Response

1. Open the captured request in **Burp Repeater**.
2. Send the original profile update request without modifying its parameters.
3. Examine the server's response.

**Response Details:**

- **HTTP Status:** `302 Found`
- **Location:** `/my-account`
- **Content-Type:** `application/json; charset=utf-8`

The response contains the updated account information:

```json
{
  "username": "wiener",
  "email": "test@normal-user.net",
  "apikey": "[REDACTED]",
  "roleid": 1
}
```

**Finding:**

The server response exposes the `roleid` property of the authenticated user. The normal user's current role identifier is `1`.

This observation provides a useful lead for investigating whether the application allows users to modify their own role through the profile update functionality.

![Profile Update Response](images/04_profile_update_response.png)


## Step 5 — Modify the User Role

1. Return to the captured `POST /my-account/change-email` request in **Burp Repeater**.
2. Add the `roleid` parameter to the JSON request body and set its value to `2`.

**Modified Request Body:**

```json
{
  "email": "test@normal-user.net",
  "roleid": 2
}
```

3. Send the modified request to the server.
4. Inspect the response and verify the returned `roleid` value.

**Response:**

```json
{
  "username": "wiener",
  "email": "test@normal-user.net",
  "apikey": "[REDACTED]",
  "roleid": 2
}
```

**Finding:**

The application accepted the additional `roleid` parameter and updated the user's role from `1` to `2`.

**Vulnerability Analysis:**

The profile update endpoint allows users to modify a privileged account property that should not be under their control. This is an example of **Mass Assignment**, which results in **Privilege Escalation**.

![Modified User Role](images/05_roleid_modified.png)


## Step 6 — Access the Admin Panel

1. Return to the browser after successfully modifying the user's `roleid` to `2`.
2. Navigate to the `/admin` endpoint.
3. Observe that the admin panel is now accessible.
4. Identify the users listed in the admin panel.

**Finding:**

The application grants access to the admin panel after the user's `roleid` is changed from `1` to `2`.

The admin panel displays two users:

- `wiener`
- `carlos`

Both users have an available **Delete** option.

This confirms that modifying the `roleid` parameter successfully resulted in administrative privileges.

![Admin Panel Access](images/06_admin_panel.png)


## Step 7 — Delete the User Carlos

1. Locate the `carlos` account in the admin panel.
2. Click the **Delete** option next to the `carlos` user.
3. Confirm that the deletion operation is completed successfully.
4. Verify that PortSwigger Web Security Academy displays the **Lab solved** message.

**Result:**

The `carlos` user was successfully deleted using the admin panel after gaining administrative privileges through role modification.

![Lab Solved](images/07_lab_solved.png)

---

## Conclusion

This lab demonstrated a **Mass Assignment** vulnerability that led to **Privilege Escalation**.

The profile update endpoint (`POST /my-account/change-email`) accepted an additional `roleid` parameter supplied by the client. By changing the value from `1` to `2`, it was possible to obtain administrative privileges and access the `/admin` panel.

The vulnerability allowed an ordinary authenticated user to modify a privileged account property and perform administrative actions, including deleting another user.

**Key Takeaways:**

- Sensitive account properties must not be blindly accepted from client-side input.
- Applications should explicitly define which fields users are allowed to update.
- Authorization checks must be enforced server-side.
- Mass Assignment vulnerabilities can lead to privilege escalation and unauthorized administrative actions.