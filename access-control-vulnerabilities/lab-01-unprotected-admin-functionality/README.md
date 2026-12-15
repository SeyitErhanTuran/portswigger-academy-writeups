# Lab: Unprotected admin functionality

## Lab Description

This lab has an unprotected admin panel that can be accessed without authentication.

To solve the lab, access the admin panel and delete the user `carlos`.


## Step 1 — Access the Target Application

1. Open the lab using the **Access the lab** button on PortSwigger Web Security Academy.
2. Navigate to the target application's homepage.
3. Observe the application and identify its accessible functionality before performing further analysis.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Inspect the robots.txt File

1. Navigate to the `/robots.txt` file on the target application's domain.
2. Examine the contents of the file.
3. Identify the `Disallow` directive revealing the administrative directory.

The `robots.txt` file contains the following entry:

```text
User-agent: *
Disallow: /administrator-panel
```

**Finding:**

The `/administrator-panel` path is explicitly listed in the `robots.txt` file. This reveals the location of the application's administrative panel.

![robots.txt Analysis](images/02_robots_txt.png)


## Step 3 — Access the Administrative Panel

1. Navigate directly to the `/administrator-panel` path identified in the `robots.txt` file.
2. Observe whether the application requires authentication or authorization.
3. Verify that the administrative panel is accessible without logging in.
4. Inspect the administrative interface and identify the available user management functionality.

**Vulnerability Analysis:**

The administrative panel is directly accessible without authentication. The application does not properly restrict access to this administrative functionality.

The panel also exposes user management operations, including the ability to delete user accounts.

![Administrative Panel Access](images/03_admin_panel_access.png)


## Step 4 — Delete the Target User

1. Locate the `carlos` user account in the administrative panel.
2. Click the **Delete** button associated with the account.
3. Verify that the user account is successfully deleted.
4. Confirm that the lab displays the successful completion message.

**Result:**

The `carlos` user account was successfully deleted without requiring administrative authentication.

![Lab Completion](images/04_lab_completed.png)



## Conclusion

The application exposes its administrative panel through the `/administrator-panel` path, which is disclosed in the `robots.txt` file.

The administrative functionality lacks proper access control, allowing unauthenticated users to access the panel and perform privileged operations, including deleting user accounts.

This vulnerability demonstrates the security risks of relying on obscurity rather than implementing proper server-side authorization checks.