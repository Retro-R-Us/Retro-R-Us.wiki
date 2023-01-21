
## Login/Register Route
```bash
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
```