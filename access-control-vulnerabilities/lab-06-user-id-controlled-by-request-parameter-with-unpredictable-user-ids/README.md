# Lab: User ID controlled by request parameter, with unpredictable user IDs

## Lab Description

This lab contains a horizontal privilege escalation vulnerability on the user account page. Unlike the previous lab, users are identified by unpredictable GUIDs instead of easily guessable identifiers.

The objective is to discover the GUID belonging to `carlos`, access his account information, retrieve his API key, and submit it as the solution.

The application provides the following credentials:

- **Username:** `wiener`
- **Password:** `peter`


## Step 1 — Access the Target Application

1. Open the lab using the **Access the lab** button on PortSwigger Web Security Academy.
2. Navigate to the target application's homepage.
3. Inspect the available content and navigation links.
4. Look for user-related information and profile references.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Log In and Identify Your GUID

1. Log in using the provided credentials:
   - Username: `wiener`
   - Password: `peter`
2. Open the My account page.
3. Inspect the URL and identify the GUID in the `id` parameter.
4. Record the GUID associated with the `wiener` account.

**Finding:**

The application uses a GUID to identify users instead of a predictable username.

![User Account Page](images/02_user_account.png)


## Step 3 — Identify Carlos's GUID Through the Blog

1. Return to the application's homepage.
2. Browse the available blog posts.
3. Locate a blog post authored by `carlos`.
4. Click the author's name to navigate to the author's blog page.
5. Inspect the `userId` parameter in the resulting URL.

**Finding:**

The blog author link exposes a GUID associated with Carlos.

```text
/blogs?userId=06ab4636-846f-462b-9e97-969032465fb6
```

This GUID is a candidate identifier for Carlos's account and will be verified in the next step.


## Step 4 — Analyze the Blog Request and Identify the GUID

1. Open Burp Suite and navigate to **Proxy → HTTP history**.
2. Locate the request containing Carlos's blog user ID:

   `GET /blogs?userId=06ab4636-846f-462b-9e97-969032465fb6`

3. Send the request to Repeater and inspect the response.
4. Verify that the response displays the blog content associated with Carlos's author page.
5. Observe that the My account navigation link still references Wiener's GUID.

**Finding:**

The blog page uses the following GUID to identify the author:

```text
06ab4636-846f-462b-9e97-969032465fb6
```

The response displays the blog post titled **Interviews**, while the authenticated session remains associated with `wiener`.

This provides a candidate GUID for Carlos, which will be tested against the My account endpoint in the next step.

![Carlos Blog Request and Response](images/03_carlos_blog_request.png)


## Step 5 — Access Carlos's Account Using His GUID

1. Open the previously captured blog request in Burp Suite Repeater.
2. Change the request path from `/blogs?userId=...` to `/my-account?id=...`.
3. Use the GUID discovered in the previous step:

   `06ab4636-846f-462b-9e97-969032465fb6`

4. Keep the authenticated session associated with `wiener`.
5. Send the request and inspect the response.

**Finding:**

The server returned Carlos's account information even though the request was sent using Wiener's authenticated session.

The response contained:

- Username: `carlos`
- API key: `[REDACTED]`

The navigation link still referenced Wiener's GUID, confirming that the authenticated session belonged to Wiener while the requested account belonged to Carlos.

This confirms an **IDOR vulnerability** resulting in **horizontal privilege escalation**.

![Carlos Account Access](images/04_carlos_account_access.png)


## Step 6 — Solve the Lab

1. Return to the lab page.
2. Click **Submit solution**.
3. Submit the API key retrieved from Carlos's account.
4. Verify that the lab status changes to **Solved**.

![Lab Solved](images/05_lab_solved.png)

---

## Conclusion

This lab demonstrated an **IDOR (Insecure Direct Object Reference)** vulnerability resulting in **horizontal privilege escalation**.

Although the application identified users with unpredictable GUIDs, the GUID belonging to Carlos was exposed through the blog author link.

By replacing Wiener's GUID with Carlos's GUID in the `/my-account?id=` parameter, it was possible to access Carlos's account information and retrieve his API key without changing the authenticated session.

**Key Takeaways:**

- Unpredictable identifiers do not replace proper authorization checks.
- GUIDs can still be vulnerable to IDOR when exposed through application functionality.
- Applications must verify that the authenticated user is authorized to access the requested resource.
- Authorization checks must be enforced on the server side for every relevant request.