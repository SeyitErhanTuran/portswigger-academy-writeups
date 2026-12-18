# Lab: Referer-based access control

## Lab Description

This lab implements access control based on the HTTP `Referer` header.

The objective is to exploit the flawed access control mechanism and promote the regular `wiener` user to administrator.

## Step 1: Inspecting the Administrator Panel

First, I logged in using the administrator credentials provided by the lab.

After accessing the admin panel, I inspected the available user management functionality.

The panel provided options to upgrade and downgrade user roles.

**Screenshot:**

![Administrator Panel](images/01_administrator_panel.png)

## Step 2: Analyzing the Role Upgrade Request

After clicking the **Upgrade** button for the `wiener` user, I intercepted the following HTTP request using Burp Suite:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <LAB-HOST>
Referer: https://<LAB-HOST>/admin
```

### Observations

- The application uses the `GET` method to perform a role upgrade.
- The target username and requested action are provided through URL parameters.
- The request includes a `Referer` header pointing to the administrator panel.

The presence of the `Referer` header is particularly important because the lab description indicates that access control relies on this header.

**Screenshot:**

![Role Upgrade Request](images/02_role_upgrade_request.png)

## Step 3: Bypassing the Access Control

To test the access control mechanism, I logged out of the administrator account and logged in as the regular user `wiener`.

I then modified the intercepted request in Burp Suite Repeater:

- Replaced the administrator session cookie with the session cookie of the `wiener` account.
- Kept the `Referer` header pointing to `/admin`.
- Preserved the original endpoint and query parameters.

I sent the modified request using the regular user's session.

The server responded with `302 Found`, and the lab was marked as **Solved**.

This confirmed that the application allowed a regular user to perform an administrator-only action by supplying a trusted-looking `Referer` header.

**Screenshot:**

![Privilege Escalation](images/03_privilege_escalation.png)

## Conclusion

The application relied on the HTTP `Referer` header to determine whether a user could perform an administrative action.

Because the `Referer` header is controlled by the client, it can be modified or supplied manually. The application failed to independently verify the user's authorization before processing the role upgrade request.

As a result, a regular user could exploit this weakness to escalate their privileges to administrator.

## Security Impact

- Unauthorized privilege escalation.
- Broken Access Control.
- Unauthorized access to administrative functionality.
- Potential compromise of other user accounts and application data.

## Remediation

- Enforce authorization checks on the server side for every privileged operation.
- Never use the `Referer` header as an authorization mechanism.
- Verify the authenticated user's role and permissions before processing sensitive requests.
- Apply access control consistently across all endpoints and HTTP methods.