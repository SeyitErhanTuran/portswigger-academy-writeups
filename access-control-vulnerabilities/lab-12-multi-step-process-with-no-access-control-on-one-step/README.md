# Lab: Multi-step process with no access control on one step

## Lab Description

This lab contains an admin panel with a flawed multi-step process for changing a user's role.

The objective is to exploit missing access control on one of the steps in this process and promote the `wiener` user to administrator.

## Step 1: Inspecting the Administrator Panel

First, I logged in using the administrator credentials provided by the lab:

- Username: `administrator`
- Password: `admin`

After logging in, I accessed the admin panel and observed the available user management actions.

The panel contained the following options:

- **Upgrade** – Promote a user to administrator.
- **Downgrade** – Revoke a user's administrator privileges.

These actions will be investigated to understand how the multi-step role-changing process works.

**Screenshot:**

![Administrator Panel](images/01_administrator_panel.png)

## Step 2: Capturing the Role Upgrade Request

I clicked the **Upgrade** button next to the `wiener` user while logged in as the administrator.

Using Burp Suite, I intercepted the following request:

```http
POST /admin-roles HTTP/1.1
Host: <LAB-HOST>
Cookie: session=[REDACTED]
Content-Type: application/x-www-form-urlencoded

username=wiener&action=upgrade
```

The request contains the following parameters:

- `username=wiener`: Specifies the user whose role will be changed.
- `action=upgrade`: Specifies the role upgrade operation.

I sent the captured request to Burp Suite Repeater for further investigation.

The server returned `200 OK` and displayed a confirmation page containing a form with the following hidden parameters:

```html
<input type="hidden" name="action" value="upgrade">
<input type="hidden" name="confirmed" value="true">
<input type="hidden" name="username" value="wiener">
```

This revealed that the role-changing process consists of multiple steps. The first request initiates the operation, while the second request confirms it.

**Screenshots:**

![Role Upgrade Request](images/02_role_upgrade_request.png)

![Role Upgrade Confirmation Page](images/03_upgrade_confirmation_page.png)

## Step 3: Bypassing Access Control on the Confirmation Step

After identifying the confirmation request, I logged out of the administrator account and logged in as the regular user `wiener`.

I then modified the request in Burp Suite Repeater by using the `wiener` session cookie and adding the `confirmed=true` parameter.

The modified request was:

```http
POST /admin-roles HTTP/2
Host: <LAB-HOST>
Cookie: session=[REDACTED]
Content-Type: application/x-www-form-urlencoded

username=wiener&action=upgrade&confirmed=true
```

The server returned `302 Found`, and the lab was marked as solved.

This confirmed that the application did not properly enforce access control on the confirmation step. As a result, a regular user could directly submit the second-stage request and promote themselves to administrator.

**Screenshot:**

![Privilege Escalation](images/04_privilege_escalation.png)

## Conclusion

The vulnerability occurred because the application enforced access control inconsistently across the multi-step role-changing process.

Although the initial request required administrator privileges, the confirmation step did not perform the necessary authorization check.

By directly submitting the confirmation request with a regular user's session, I successfully escalated my privileges to administrator.

## Key Takeaways

- Every step in a multi-step process must enforce server-side authorization.
- Hidden form fields are not security controls.
- Users can directly submit requests without following the intended application workflow.
- Access control must be verified on the server for every sensitive operation.

## Recommended Mitigations

- Enforce server-side authorization checks on every step of sensitive workflows.
- Never rely on hidden form fields or client-side workflow restrictions for security.
- Verify the user's permissions before executing role changes.
- Ensure that authorization checks remain consistent throughout multi-step processes.




