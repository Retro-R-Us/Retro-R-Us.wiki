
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