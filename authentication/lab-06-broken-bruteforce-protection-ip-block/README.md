# Lab: Broken brute-force protection, IP block

## Lab Description

This lab is vulnerable due to a logic flaw in its password brute-force protection.

The objective is to exploit this flaw, discover the victim's password through brute-force attempts, and access the victim's account page.

## Step 1: Analyzing the Login Request

I started by logging in to the application using the provided credentials:

- Username: `wiener`
- Password: `peter`

I intercepted the login request using Burp Suite and examined the server's response.

The request was sent to the `/login` endpoint:

```http
POST /login HTTP/2

username=wiener&password=peter
```

The server returned `302 Found` with a redirect to the authenticated account page:

```http
HTTP/2 302 Found
Location: /my-account?id=wiener
```

The response also included a new session cookie.

**Observations:**

- The provided credentials were accepted.
- The server redirected the authenticated user to `/my-account?id=wiener`.
- A new session cookie was issued.

**Analysis:**

This confirmed that the provided credentials were valid and established the application's normal login behavior as a baseline for further testing.

**Screenshot:**

![Successful Login Request and Response](images/01_baseline_login.png)


## Step 2: Testing the Brute-Force Protection

After establishing the normal login behavior, I started testing the application's brute-force protection.

I reused the login request and changed the credentials to:

- Username: `carlos`
- Password: `test`

I sent multiple login attempts using Burp Repeater.

**Observations:**

The first three requests returned an invalid password response.

However, the fourth request triggered the application's IP-based protection.

The server returned the following error message:

```html
<p class=is-warning>You have made too many incorrect login attempts. Please try again in 1 minute(s).</p>
```

**Analysis:**

The application allowed three consecutive unsuccessful login attempts before temporarily blocking further attempts.

This demonstrated that the application implemented an IP-based brute-force protection mechanism.

The behavior of this protection will be investigated further to identify the logic flaw described in the lab.

**Screenshot:**

![IP-Based Brute-Force Protection Triggered](images/02_bruteforce_protection_triggered.png)


## Step 3: Identifying the Brute-Force Protection Logic Flaw

After triggering the IP-based protection, I investigated whether successfully authenticating with another account would affect the failed login attempt counter.

I performed the following tests using Burp Repeater:

**Test 1:**

- Sent three consecutive unsuccessful login attempts using `carlos` and an incorrect password.
- Attempted to log in using the valid `wiener:peter` credentials.
- The application returned the too many incorrect login attempts message instead of allowing the login.

**Test 2:**

- Sent two unsuccessful login attempts using `carlos` and an incorrect password.
- Successfully logged in using the valid `wiener:peter` credentials.
- Repeated the same sequence and observed that the application continued allowing new attempts against `carlos`.

**Observations:**

Successful authentication using the `wiener` account appeared to reset the failed login attempt counter.

However, after three consecutive unsuccessful attempts, the IP-based protection was triggered before the successful login could take place.

**Analysis:**

These observations indicate a potential logic flaw in the brute-force protection mechanism.

The application appears to reset the failed login counter after a successful authentication, allowing an attacker to alternate between failed login attempts against a victim account and successful logins using their own account.

This behavior weakens the IP-based brute-force protection and may allow attackers to perform significantly more password attempts than intended.

**Screenshot:**

![Successful Login Resets the Failed Attempt Counter](images/03_bruteforce_counter_reset.png)


## Step 4: Bypassing the Brute-Force Protection

I configured Burp Suite Intruder using a Pitchfork attack with two payload positions: `username` and `password`.

The username payload alternated between `wiener` and `carlos`, while the password payload contained two password guesses followed by `peter`. This allowed a successful login to the `wiener` account after every two failed login attempts against `carlos`.

I also configured the Resource Pool with **Maximum concurrent requests = 1** to ensure that requests were processed sequentially.

During the attack, I identified a successful login attempt for `carlos` when the response returned **HTTP/2 302 Found** for the password.

**Screenshot:**

![Intruder Attack Results](images/04_intruder_results.png)


## Step 5: Verifying Successful Account Access

After identifying the valid password through the Intruder attack, I opened the application in a normal browser session.

I logged in using the discovered credentials for the `carlos` account.

The application successfully authenticated me and redirected me to the victim's account page:

```text
/my-account?id=carlos
```

**Observations:**

- The login was successful.
- I gained access to Carlos's account page.
- PortSwigger confirmed that the lab was solved.

**Analysis:**

This confirmed that the discovered credentials were valid and that the brute-force protection bypass was successful.

The lab was successfully completed by exploiting the logic flaw in the application's IP-based brute-force protection mechanism.

**Screenshot:**

![Lab Successfully Solved](images/05_lab_solved.png)

## Conclusion

This lab demonstrated how a logic flaw in IP-based brute-force protection can allow attackers to bypass login attempt restrictions.

By alternating unsuccessful login attempts against a victim account with successful authentication to an attacker-controlled account, the failed login counter could be repeatedly reset.

This made it possible to perform password brute-force attempts beyond the intended protection limit.

The lab highlights the importance of implementing reliable brute-force protection mechanisms that cannot be bypassed through authentication state changes.

