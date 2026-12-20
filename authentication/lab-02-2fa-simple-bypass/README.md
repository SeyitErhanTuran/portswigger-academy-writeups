# Lab: 2FA Simple Bypass

## Lab Description

This lab demonstrates a vulnerability in a two-factor authentication (2FA) implementation that allows an attacker to bypass the verification step.

The objective is to access Carlos's account page without knowing his 2FA verification code.


## Step 1: Analyzing the Login Flow

I started by logging in with the provided credentials for the `wiener` account.

After submitting the username and password, the application returned the following response:

```http
HTTP/2 302 Found
Location: /login2
```

This indicated that the primary authentication step was successful and the application redirected me to the second authentication step.

I then examined the `GET /login2` request and its response.

The server returned a 2FA verification form requesting a four-digit security code:

```html
<input required type=text name=mfa-code>
```

At this point, the application had authenticated the username and password but was still requesting the second authentication factor.

**Screenshot:**

![Initial Login and 2FA Flow](images/01_login_and_2fa_flow.png)
![Initial Login and 2FA Flow](images/01a_login_and_2fa_flow.png)


## Step 2: Bypassing the 2FA Verification

While on the 2FA verification page, I attempted to access the account page directly by navigating to `/my-account`.

The application allowed access to the account page without requiring the 2FA verification code.

This demonstrated that the application did not properly enforce the second authentication factor before granting access to protected resources.

**Screenshot:**

![Accessing Account Page Without 2FA](images/02_2fa_bypass.png)


## Step 3: Accessing Carlos's Account

After confirming that the 2FA verification could be bypassed, I logged out of the `wiener` account.

I then authenticated using the provided credentials for Carlos:

- Username: `carlos`
- Password: `montoya`

After the application redirected me to `/login2`, I skipped the 2FA verification step and navigated directly to `/my-account`.

The application granted access to Carlos's account without requesting the 2FA security code.

PortSwigger confirmed that the lab was solved.

**Screenshot:**

![Accessing Carlos's Account Without 2FA](images/03_carlos_account_access.png)

## Conclusion

This lab demonstrated a simple but critical 2FA bypass caused by improper authentication enforcement.

Although the application required a second authentication factor after the username and password were accepted, it did not verify that the 2FA process had been completed before granting access to protected account pages.

The vulnerability allowed an authenticated user to bypass the second authentication step by directly navigating to `/my-account`.

### Security Recommendations

- Enforce 2FA verification on the server side before granting access to protected resources.
- Maintain a distinct authentication state until all required authentication factors have been successfully verified.
- Validate the user's authentication state on every protected endpoint.
- Never rely on client-side navigation or the expected login flow as an access control mechanism.
- Ensure that incomplete authentication sessions cannot access sensitive account functionality.

The key takeaway is that successful password verification must not be treated as full authentication when 2FA is enabled.</