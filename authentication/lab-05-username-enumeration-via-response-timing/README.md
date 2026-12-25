### Step 1: Analyzing the Login Response

I started by navigating to the login page and submitting an arbitrary username and password.

I intercepted the resulting HTTP request using Burp Suite.

**HTTP Request:**

```http
POST /login HTTP/2
Host: <lab-host>
Content-Type: application/x-www-form-urlencoded

username=test&password=test
```

**HTTP Response:**

```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 3245
```

The response contained the following error message:

```text
Invalid username or password.
```

**Analysis:**

The application returned an HTTP `200 OK` response after receiving invalid credentials.

The response length was 3245 bytes, and the server displayed a generic authentication error.

This request was recorded as the baseline for subsequent response time comparisons.

**Screenshot:**

![Baseline Login Response](images/01_baseline_login_response.png)


### Step 2: Testing IP-Based Brute-Force Protection

Added the `X-Forwarded-For` header to the login request to investigate whether the application supports IP spoofing.

**Request:**
```http
POST /login HTTP/2
Host: <lab-host>
X-Forwarded-For: 1.1.1.1
Content-Type: application/x-www-form-urlencoded

username=test&password=test
```

**Observations:**

- Using `X-Forwarded-For: 1.1.1.1` returned the following warning:

  `You have made too many incorrect login attempts. Please try again in 30 minute(s).`

- Changing the header value to `2.2.2.2` resulted in a normal invalid-credentials response:

  `Invalid username or password.`

- After multiple requests using the same IP value, the application blocked further login attempts.
- Testing with `3.3.3.3` showed that the first three requests were accepted, while the fourth request triggered the 30-minute block.

**Analysis:**

The application supports the `X-Forwarded-For` header and appears to use the supplied IP address when enforcing IP-based brute-force protection.

Changing the header value allows requests to be associated with different IP addresses. However, each IP address has its own request limit.

This behavior makes it possible to investigate the login mechanism using different IP values during the username enumeration process.

**Screenshot:**

![Rate Limit](images/02_x_forwarded_for_rate_limit.png)


### Step 3: Username Enumeration Using Response Timing

I sent the login request to Burp Intruder and selected the **Pitchfork** attack type.

I configured two payload positions:

- `X-Forwarded-For` header
- `username` parameter

The password parameter was set to a fixed string of approximately 100 characters to make response time differences more noticeable.

**Payload Configuration:**

**Payload Position 1 – X-Forwarded-For**

- Payload type: Numbers
- From: `1`
- To: `100`
- Step: `1`
- Max fraction digits: `0`

**Payload Position 2 – Username**

- Payload type: Simple list
- Payload: Candidate usernames wordlist

After starting the attack, I enabled the following result columns:

- `Response received`
- `Response completed`

**Observations:**

Most username attempts produced relatively similar response times.

However, the username `app` produced a significantly longer response time:

```text
Username: app
Response received: 594
```

**Analysis:**

The response time for `app` was significantly higher than the other username attempts.

This suggests that the application performs additional password-processing operations when a valid username is provided.

Therefore, `app` was identified as a potential valid username and selected for further verification.

**Screenshot:**

![Username Enumeration - Response Timing](images/03_username_enumeration_response_timing.png)


### Step 4: Verifying the Identified Username

To verify the potential username, I sent the identified `app` login request to Burp Repeater.

I kept the password parameter set to a fixed string of approximately 100 characters and repeated the request several times.

**Observations:**

All repeated requests for the `app` username produced response times above 500 ms.

This confirmed that the unusually high response time observed during the Intruder attack was consistent.

**Analysis:**

The repeated timing difference provided further evidence that `app` was a valid username.

The application appeared to perform additional password-processing operations for this account, resulting in longer response times.

Therefore, I identified `app` as the valid username to use in the next password brute-force stage.

**Screenshot:**

![Verifying Username Through Repeated Response Timing](images/04_username_verification_repeater.png)


### Step 5: Brute-Forcing the Identified User's Password

After identifying `app` as a valid username, I configured another Burp Intruder attack to discover its password.

I selected the **Pitchfork** attack type and configured two payload positions:

- `X-Forwarded-For` header
- `password` parameter

The username parameter was kept fixed as `app`.

**Payload Configuration:**

**Payload Position 1 – X-Forwarded-For**
- Payload type: Numbers
- From: `200`
- To: `300`
- Step: `1`
- Max fraction digits: `0`

**Payload Position 2 – Password**
- Payload type: Simple list
- Payload: Candidate passwords wordlist

After starting the attack, I examined the HTTP status codes and response differences to identify a successful login attempt.

**Observations:**

One of the requests returned:

```http
HTTP/2 302 Found
```

This response was different from the unsuccessful login attempts and indicated a successful authentication.

**Analysis:**

The `302 Found` response indicated that the application accepted the supplied credentials and redirected the user after authentication.

Therefore, I identified the correct password for the `app` account.

**Screenshot:**

![Password Brute-Force Successful Response](images/05_password_bruteforce_success.png)


### Step 6: Accessing the User Account

After identifying the valid username and password, I navigated to the login page through the browser.

I submitted the discovered credentials and successfully logged in to the `app` account.

The application redirected me to the authenticated account page, confirming that the credentials were valid.

**Observations:**

- Login was successful.
- The authenticated account page was accessible.
- The PortSwigger lab was marked as solved.

**Analysis:**

The successful login confirmed that the response timing vulnerability could be used to enumerate valid usernames and subsequently brute-force their passwords.

**Screenshot:**

![Successful Login and Lab Completion](images/06_lab_solved.png)