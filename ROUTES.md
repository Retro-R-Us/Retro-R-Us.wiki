# Accessories

## Getting All Accessories

```bash
fetch(`${BASEURL}/accessories`, {
  headers: {
     "Content-Type": "application/json"
  }
}
```

## Getting Accessory by ID

```bash
fetch(`${BASEURL}/accessories/${**ACCESSORY-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Getting Accessories by Console

```bash
fetch(`${BASEURL}/accessories/console/${**CONSOLE**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Creating a new Accessory

```bash
fetch(`${BASEURL}/accessories`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    console:
    price:
  })
```

## Updating an Accessory By It's ID

```bash
fetch(`${BASEURL}/accessories/${**ACCESSORY-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    console:
    price:
  })
```

## Deleting an Accessory By It's ID

```bash
fetch(`${BASEURL}/accessories/${**ACCESSORY-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }
```


# Cart

## Creating a New Cart

```bash
fetch(`${BASEURL}/cart`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    orderId: 
    quantity:
    userId:
  })
```

## Deleting a Cart by ID

```bash
fetch(`${BASEURL}/cart/${**CART-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }
```

## Updating a Cart by ID

```bash
fetch(`${BASEURL}/cart/${**CART-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    userId: 
    quantity:
    gameId:
    consoleId:
    accessoryId:
    collectibleId:
  })
```


# Collectibles

## Getting All Collectibles

```bash
fetch(`${BASEURL}/collectibles`, {
  headers: {
     "Content-Type": "application/json"
  }
}
```

## Creating a Collectible Listing

```bash
fetch(`${BASEURL}/collectibles`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    console:
    price:
  })
```

## Getting a Collectible by ID

```bash
fetch(`${BASEURL}/collectibles/${**COLLECTIBLE-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Updating a Collectible by ID

```bash
fetch(`${BASEURL}/collectibles/${**COLLECTIBLE-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    console:
    price:
  })
```

## Getting a Collectible By Console

```bash
fetch(`${BASEURL}/collectibles/console/${**CONSOLE**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Deleting a Console by ID

```bash
fetch(`${BASEURL}/collectibles/${**COLLECTIBLE-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }
```


# Consoles

## Getting All Consoles
```bash
fetch(`${BASEURL}/consoles`, {
  headers: {
     "Content-Type": "application/json"
  }
}
```

## Creating a Console Listing

```bash
fetch(`${BASEURL}/consoles`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    year:
    price:
  })
```

## Getting a Console by ID

```bash
fetch(`${BASEURL}/consoles/${**CONSOLE-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Updating a Console Listing by ID

```bash
fetch(`${BASEURL}/consoles/${**CONSOLE-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    price:
  })
```

## Getting a Console By Year

```bash
fetch(`${BASEURL}/consoles/year/${**YEAR**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Deleting a Console by ID

```bash
fetch(`${BASEURL}/consoles/${**CONSOLE-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }
```


# Games

## Getting All Games

```bash
fetch(`${BASEURL}/games`, {
  headers: {
     "Content-Type": "application/json"
  }
}
```

## Creating a Game Listing

```bash
fetch(`${BASEURL}/games`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    console:
    year:
    price:
  })
```

## Getting a Game by ID

```bash
fetch(`${BASEURL}/games/${**GAME-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Updating a Game by ID

```bash
fetch(`${BASEURL}/games/${**GAME-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    console:
    year:
    price:
  })
```

## Getting a Game By Console

```bash
fetch(`${BASEURL}/games/console/${**CONSOLE**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```

## Deleting a Game by ID

```bash
fetch(`${BASEURL}/games/${**GAME-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }
```

## Getting a Game By Year

```bash
fetch(`${BASEURL}/games/year/${**YEAR**}`, {
  headers: {
     "Content-Type": "application/json"
  }
```


# Orders

## Getting All Orders

```bash
fetch(`${BASEURL}/order`, {
  headers: {
    "Content-Type": "application/json"
  }
```

## Creating an Order

```bash
fetch(`${BASEURL}/order`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  }
  body: JSON.stringify({
    orderId: 
    status:
    cart:
  })
```

## Updating an Order by ID

```bash
fetch(`${BASEURL}/order/${**ORDER-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    orderId: 
    status:
    cart:
  })
```


# Users

## Login/Register Route

```bash
fetch(`${BASEURL}/user/${**action**}`, {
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
        })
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
        })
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
        })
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
        })
```

