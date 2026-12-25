## Lab: Password Reset Broken Logic

### Lab Description

This lab demonstrates a vulnerability in a password reset mechanism that allows an attacker to manipulate the password reset process.

The objective is to reset Carlos's password and access his account page.

### Step 1: Analyzing the Password Reset Request

I started by navigating to the **Forgot your password?** page and submitting the username `wiener`.

I intercepted the resulting HTTP request using Burp Suite.

**HTTP Request:**

```http
POST /forgot-password HTTP/2
Host: <lab-host>
Content-Type: application/x-www-form-urlencoded

username=wiener
```

The application returned the following response:

```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
```

The response contained the following message:

```text
Please check your email for a reset password link.
```

**Analysis:**

The server accepted the password reset request and indicated that a reset link had been sent to the user's email address.

However, the response did not expose the reset token or the reset link directly.

The next step is to inspect the email client and analyze the password reset email and its associated link.

**Screenshot:**

![Password Reset Request](images/01_password_reset_request.png)


### Step 2: Inspecting the Password Reset Email

After submitting the password reset request for `wiener`, I opened the provided **Email client** and inspected the received email.

The email contained an account recovery link with a temporary password reset token.

**Email Details:**

- **From:** `no-reply@<lab-host>`
- **To:** `wiener@<exploit-server>`
- **Subject:** `Account recovery`

**Password Reset URL:**

```text
https://<lab-host>/forgot-password?temp-forgot-password-token=[REDACTED]
```

**Analysis:**

The password reset link contains a parameter named `temp-forgot-password-token`.

This indicates that the application uses a temporary token to identify and authorize the password reset operation.

The next step is to examine how the application handles this token when the reset link is accessed.

**Screenshot:**

![Password Reset Email](images/02_password_reset_email.png)


### Step 3: Analyzing the Password Reset Form

After opening the password reset link received by email, I examined the resulting HTTP request and server response using Burp Suite.

The application returned `HTTP/2 200 OK` and displayed a password reset form.

The HTML form contained two hidden input fields:

```html
<input required type=hidden name=temp-forgot-password-token value="[REDACTED]">
<input required type=hidden name=username value=wiener>
```

It also contained two password fields:

```html
<input required type=password name=new-password-1>
<input required type=password name=new-password-2>
```

**Analysis:**

The password reset form carries both the temporary reset token and the username through hidden HTML fields.

Since hidden fields are part of the client-side request, their values can be inspected and potentially modified.

Further testing is required to determine whether the server properly validates the relationship between the reset token and the username.

**Screenshot:**

![Password Reset Form](images/03_password_reset_form.png)


### Step 4: Inspecting the Password Reset Submission

After examining the password reset form, I entered a new password and intercepted the resulting POST request using Burp Suite.

**HTTP Request:**

```http
POST /forgot-password?temp-forgot-password-token=[REDACTED] HTTP/2
Host: <lab-host>
Content-Type: application/x-www-form-urlencoded

temp-forgot-password-token=[REDACTED]&username=wiener&new-password-1=[REDACTED]&new-password-2=[REDACTED]
```

**Analysis:**

The request contains the following parameters:

- `temp-forgot-password-token`: The temporary password reset token.
- `username`: The account username associated with the reset operation.
- `new-password-1`: The new password.
- `new-password-2`: Password confirmation.

The reset token is submitted both in the URL query string and in the POST body.

The presence of a client-controlled `username` parameter is particularly interesting and requires further investigation.

**Screenshot:**

![Password Reset POST Request](images/04_password_reset_post_request.png)


### Step 5: Analyzing the Password Reset Response

After forwarding the password reset POST request, the application returned the following response:

```http
HTTP/2 302 Found
Location: /
Content-Length: 0
```

**Analysis:**

The server responded with an HTTP redirect to the application's home page after processing the password reset request.

This indicates that the application processed the submission and redirected the browser.

However, the redirect alone does not conclusively confirm that the password was successfully changed.

The next step is to verify the result by attempting to authenticate with the updated credentials.

**Screenshot:**

![Password Reset Response](images/05_password_reset_response.png)


### Step 6: Verifying the Password Reset

After receiving the redirect response, I navigated to the login page and attempted to authenticate using the `wiener` username and the newly configured password.

The login was successful, confirming that the password reset operation had worked as expected.

I was able to access the account page using the updated credentials.

**Analysis:**

This confirmed that the password reset functionality successfully changed the account password.

The next step is to investigate whether the password reset mechanism properly validates the username and the associated reset token.

**Screenshot:**

![Successful Login After Password Reset](images/06_successful_password_reset.png)


### Step 7: Manipulating the Username Parameter

After confirming that the normal password reset process worked, I investigated whether the username parameter could be manipulated.

I generated a new password reset link for the `wiener` account and sent the corresponding POST request to Burp Repeater.

I modified only the `username` parameter, changing its value from `wiener` to `carlos`.

**Modified HTTP Request:**

```http
POST /forgot-password?temp-forgot-password-token=[REDACTED] HTTP/2
Host: <lab-host>
Content-Type: application/x-www-form-urlencoded

temp-forgot-password-token=[REDACTED]&username=carlos&new-password-1=[REDACTED]&new-password-2=[REDACTED]
```

The application returned the following response:

```http
HTTP/2 302 Found
Location: /
Content-Length: 0
```

**Analysis:**

The request was accepted and the application returned the same redirect response observed during the normal password reset process.

Notably, the reset token was originally generated for `wiener`, but the username parameter was changed to `carlos`.

This suggests a potential password reset vulnerability in which the application may trust the client-supplied username instead of securely associating the reset token with its intended account.

Further verification is required to confirm whether Carlos's password was actually changed.

**Screenshot:**

![Modified Username Password Reset Request](images/07_modified_username_request.png)


### Step 8: Accessing Carlos's Account

After submitting the modified password reset request, I navigated to the login page and attempted to authenticate using:

- **Username:** `carlos`
- **Password:** The new password configured in the modified reset request.

The authentication was successful, and I gained access to Carlos's account page.

PortSwigger confirmed that the lab was solved.

**Screenshot:**

![Successful Access to Carlos's Account](images/08_carlos_account_access.png)

## Conclusion

This lab demonstrated a broken password reset mechanism caused by improper validation of the relationship between a reset token and the target username.

The application allowed the username parameter to be modified independently of the reset token. As a result, a reset token generated for one user could be used to change another user's password.

By changing the `username` parameter from `wiener` to `carlos`, I was able to reset Carlos's password and gain access to his account.

### Security Recommendations

- Bind each password reset token to the specific user account for which it was generated.
- Never trust client-controlled username parameters when processing password reset requests.
- Validate the reset token and target account relationship on the server side.
- Use cryptographically secure, unpredictable, single-use reset tokens.
- Expire reset tokens after a short period.
- Invalidate previously issued