# Lab: Username enumeration via different responses

## Lab Description

This lab is vulnerable to username enumeration and password brute-force attacks.

The objective is to identify a valid username by analyzing differences in login responses, discover the corresponding password, and access the user's account page.


## Step 1: Analyzing the Login Request

I started by submitting a login attempt using an arbitrary username and password.

I intercepted the login request using Burp Suite and examined the server's response.

The request was sent to the `/login` endpoint:

```http
POST /login HTTP/2

username=test&password=test
```

The server returned `200 OK` with the following error message:

```html
<p class=is-warning>Invalid username</p>
```

This response provides a baseline for comparison during username enumeration.

**Screenshot:**

![Initial Login Request and Response](images/01_initial_login_request.png)


## Step 2: Configuring Intruder for Username Enumeration

I sent the captured login request to Burp Suite Intruder.

In the Positions tab, I cleared the automatically selected payload positions and marked only the username parameter as the payload position.

The request was configured as follows:

```http
POST /login HTTP/2

username=§test§&password=test
```

In the Payloads tab, I selected the `Simple list` payload type and loaded the candidate usernames wordlist provided by PortSwigger.

The password parameter was kept constant because this stage focused exclusively on identifying valid usernames.

**Screenshot:**

![Intruder Username Enumeration Configuration](images/02_intruder_username_configuration.png)


## Step 3: Identifying a Valid Username

After launching the Intruder attack, I compared the responses returned by the application.

Most requests returned the following error message:

```html
<p class=is-warning>Invalid username</p>
```

However, one request produced a different response:

```html
<p class=is-warning>Incorrect password</p>
```

The username used in this request was `ae`.

This indicates that the application recognized the username but rejected the supplied password.

Therefore, I identified `ae` as a valid username.

**Screenshot:**

![Valid Username Identified](images/03_valid_username_identified.png)


## Step 4: Configuring Intruder for Password Brute-Force

After identifying `ae` as a valid username, I configured another Intruder attack to identify the account's password.

I reused the login request and cleared all existing payload positions. This time, I marked only the password parameter as the payload position.

The request was configured as follows:

```http
POST /login HTTP/2

username=ae&password=§test§
```

I selected the `Simple list` payload type and loaded the candidate passwords wordlist provided by PortSwigger.

The username was kept constant, while Intruder was configured to test each candidate password.

**Screenshot:**

![Intruder Password Brute-Force Configuration](images/04_intruder_password_configuration.png)


## Step 5: Identifying the Correct Password

After launching the password brute-force attack, I analyzed the responses returned by the application.

One request produced a different response from the unsuccessful login attempts:

```http
HTTP/2 302 Found
Location: /my-account?id=ae
```

The redirect to the account page indicated that the application had accepted the credentials.

This allowed me to identify the correct password for the valid username `ae`.

For security reasons, the discovered password is not included in this documentation.

**Screenshot:**

![Correct Password Identified](images/05_valid_password_identified.png)


## Step 6: Accessing the Account

After identifying the correct credentials, I logged in to the application using the valid account.

The application successfully authenticated me and redirected me to the account page:

```text
/my-account?id=ae
```

The account page was accessible, and PortSwigger confirmed that the lab was solved.

**Screenshot:**

![Successful Account Access](images/06_account_access.png)

## Conclusion

This lab demonstrated how differences in authentication responses can lead to username enumeration and how insufficient protection against repeated login attempts can enable password brute-force attacks.

The vulnerability involved two weaknesses:

- **Username Enumeration:** The application returned different error messages for invalid usernames and incorrect passwords, allowing valid usernames to be identified.
- **Password Brute-Force:** The login endpoint did not sufficiently restrict repeated password attempts, allowing candidate passwords to be tested until the correct one was found.

### Security Recommendations

- Use generic authentication error messages that do not reveal whether a username exists.
- Implement rate limiting on login attempts.
- Apply progressive delays or other appropriate protections against automated login attempts.
- Enable multi-factor authentication (MFA).
- Monitor and log suspicious authentication activity.

The lab highlights the importance of secure authentication responses and effective protections against automated login attempts.