# Lab: Unprotected admin functionality with unpredictable URL

## Lab Description

This lab has an unprotected admin panel located at an unpredictable URL. However, the location of the administrative panel is disclosed somewhere within the application.

To solve the lab, access the admin panel and use it to delete the user `carlos`.


## Step 1 — Access the Target Application

1. Open the lab using the **Access the lab** button on PortSwigger Web Security Academy.
2. Navigate to the target application's homepage.
3. Observe the application and identify its accessible functionality before performing further analysis.

![Lab Homepage](images/01_lab_homepage.png)


## Step 2 — Inspect the Application Source Code

1. Return to the target application's homepage.
2. Right-click on the page and select **View page source**.
3. Examine the HTML and JavaScript source code for potentially sensitive information.
4. Search for references to administrative functionality or hidden application paths.

The source code contains the following JavaScript:

```javascript
var isAdmin = false;

if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-fff5ax');
    adminPanelTag.innerText = 'Admin panel';
    topLinksTag.append(adminPanelTag);
}
```

**Finding:**

The JavaScript source code reveals the administrative panel's URL:

`/admin-fff5ax`

Although the admin panel link is not displayed when `isAdmin` is set to `false`, its URL is still exposed in the client-side source code.

![Page Source Analysis](images/02_page_source_analysis.png)


## Step 3 — Access the Administrative Panel

1. Return to the target application's homepage.
2. Append the discovered path `/admin-fff5ax` to the lab's domain in the browser's address bar.
3. Navigate to the resulting URL.
4. Observe that the administrative panel is accessible without authentication.
5. Inspect the user management section and identify the available user accounts.

**Finding:**

The administrative panel is directly accessible without authentication. It displays the registered users, including `carlos` and `wiener`, along with Delete buttons.

![Administrative Panel Access](images/03_admin_panel_access.png)


## Step 4 — Delete the User `carlos`

1. Locate the `carlos` account in the administrative panel.
2. Click the **Delete** button associated with the `carlos` account.
3. Verify that the user is removed from the user list.
4. Confirm that PortSwigger Web Security Academy marks the lab as solved.

**Result:**

The `carlos` account was successfully deleted, and the lab was marked as solved.

![Lab Completed](images/04_lab_completed.png)


## Conclusion

The lab demonstrates an access control vulnerability caused by the absence of server-side authorization checks on the administrative panel.

Although the administrative URL was not predictable, it was disclosed in the client-side JavaScript source code. By discovering this URL, it was possible to access the administrative functionality without authentication and delete the `carlos` user.

This demonstrates why sensitive administrative functionality must be protected by proper server-side authentication and authorization checks.