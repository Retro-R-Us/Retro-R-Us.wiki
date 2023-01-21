
## Login/Register Route

```bash
fetch(`${BASEURL}/user/${action}`, {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                username: username,
                password: password,
                email: email,
                admin: admin
            })
        });
```

## Getting the Currently Logged In User Data

```bash
fetch(`${BASEURL}/user/me`, {
            headers: {
                "Content-Type": "application/json",
                Authorization: `Bearer ${token}`,
            },
            body: JSON.stringify({
                username: username,
            }),
        });
```

## Updating the User's Password

```bash
fetch(`${BASEURL}/user/update`, {
            headers: {
                "Content-Type": "application/json",
                "Authorization": `Bearer ${token}`,
            },
            body: JSON.stringify({
                username: username,
                oldPassword: oldPass,
                newPassword: newPass
            }),
        });
```

## Checking the User for admin permissions

```bash
fetch(`${BASEURL}/user/update`, {
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                username: username
            }),
        });
```