## Lab: Username Enumeration via Subtly Different Responses

### Lab Description

This lab is vulnerable to username enumeration and password brute-force attacks.

The objective is to identify a valid username, discover its password, and access the corresponding account page.

### Step 1: Analyzing the Login Response

I started by navigating to the login page and submitting an arbitrary username and password.

I intercepted the resulting HTTP request using Burp Suite.

**HTTP Request:**

```http
POST /login HTTP/1.1
Host: <lab-host>
Content-Type: application/x-www-form-urlencoded

username=test&password=test
```

**HTTP Response:**

```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 3352
```

The response contained the following error message:

```text
Invalid username or password.
```

**Analysis:**

The application returned an HTTP `200 OK` response and displayed a generic authentication error after receiving the invalid credentials.

The response length was 3352 bytes.

This response was recorded as the baseline for comparison with subsequent login attempts.

At this stage, no valid username had been identified.

The next step is to investigate whether different usernames produce subtle differences in the server's responses.

**Screenshot:**

![Baseline Login Response](images/01_baseline_login_response.png)


### Step 2: Enumerating Valid Usernames Using Grep - Extract

After configuring Burp Intruder, I navigated to the **Settings** tab and configured the **Grep - Extract** feature.

I added the authentication error message `Invalid username or password.` as the extraction expression by selecting it directly from the HTTP response.

After starting the Intruder attack with the candidate usernames wordlist, I examined the extracted response values.

**Observed Response Difference:**

For invalid usernames, the application returned:

```text
Invalid username or password.
```

However, one username produced a slightly different response:

```text
Invalid username or password
```

The only difference was the missing period at the end of the error message.

**Identified Username:**

```text
app
```

**Analysis:**

The application revealed valid usernames through a subtle difference in the punctuation of its authentication error message.

Although the error messages appeared almost identical, the missing period indicated that the username `app` was valid.

This demonstrates how seemingly insignificant differences in authentication responses can enable username enumeration.

The next step is to brute-force the password associated with the identified username.

**Screenshot:**

![Username Enumeration Using Grep Extract](images/02_username_enumeration_grep_extract.png)


### Step 3: Brute-Forcing the Password

After identifying the valid username `app`, I configured Burp Intruder to perform a password brute-force attack.

I modified the login request to keep the username fixed and test different passwords.

**HTTP Request:**

```http
POST /login HTTP/2
Host: <lab-host>
Content-Type: application/x-www-form-urlencoded

username=app&password=[PAYLOAD]
```

I loaded the provided **Candidate passwords** wordlist and started the Intruder attack.

After examining the results, I identified the correct password.

**Successful Authentication Response:**

```http
HTTP/2 302 Found
Location: /my-account?id=app
Set-Cookie: session=[REDACTED]
Content-Length: 0
```

**Analysis:**

The server returned an HTTP `302 Found` response and redirected the authenticated user to `/my-account?id=app`.

Unlike unsuccessful login attempts, the successful authentication response established a new session and redirected the user to their account page.

This indicated that the correct password had been identified.

The next step is to follow the redirect and verify access to the account page.

**Screenshot:**

![Successful Login Response](images/03_successful_login_response.png)


### Step 4: Accessing the Identified User Account

After identifying the valid username and discovering its password, I navigated to the login page and authenticated using the discovered credentials.

The authentication was successful, and I was redirected to the account page associated with the `app` user.

PortSwigger confirmed that the lab was solved.

**Analysis:**

Successful authentication confirmed that both the enumerated username and the discovered password were valid.

The lab demonstrated how subtle differences in authentication error messages can expose valid usernames, allowing an attacker to perform targeted password brute-force attacks.

By combining username enumeration with password brute-forcing, I gained access to the identified user's account.

**Screenshot:**

![Successful Account Access](images/04_successful_account_access.png)

## Conclusion

This lab demonstrated how subtle differences in authentication responses can lead to username enumeration and subsequent password brute-force attacks.

The application returned slightly different error messages depending on whether the submitted username was valid.

For invalid usernames, the response contained:

```text
Invalid username or password.
```

For the valid username `app`, the response omitted the final period:

```text
Invalid username or password
```

By using Burp Suite Intruder with the **Grep - Extract** feature, I identified the valid username `app`.

I then performed a password brute-force attack using the provided candidate password list and successfully authenticated to the account.

### Security Recommendations

- Return identical authentication error messages regardless of whether the username or password is incorrect.
- Ensure that response bodies, lengths, status codes, and other observable response characteristics do not reveal username validity.
- Implement rate limiting and progressive delays for repeated login attempts.
- Consider temporary account lockout policies with safeguards against denial-of-service abuse.
- Implement multi-factor authentication (MFA) to provide an additional layer of account protection.
- Monitor and log suspicious authentication patterns, including repeated login attempts against multiple usernames or passwords.