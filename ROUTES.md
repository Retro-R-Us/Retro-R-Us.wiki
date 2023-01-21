## EXAMPLE GET REQUEST:

* Be sure to be setting the right function arguments
  * Cross-reference whether those arguments are variables or deconstructed variables
* Be sure to set the catch as a console.error
* Be sure to mark the function as export
* Be sure to set the function as asynchronous
* Give the function name something obvious but simple
* ### **_Try your best not to copy the following works to allow yourself to develop a routine on writing AJAX calls_**

```bash
export const isAdmin = async (username) => {
    try {
        const response = await fetch(`${BASEURL}/user/update`, {
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                username: username
            }),
        });

        const data = await response.json();
        return data;
    } catch {
        console.error(error);
    }
}
```

***
***
***

# Accessories

## Getting All Accessories

```bash
const response = await fetch(`${BASEURL}/accessories`, {
  headers: {
     "Content-Type": "application/json"
  }
}

const result = await response.json();
return result;
```

## Getting Accessory by ID

```bash
const response = await fetch(`${BASEURL}/accessories/${**ACCESSORY-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }
const result = await response.json();
return result;
```

## Getting Accessories by Console

```bash
const response = await fetch(`${BASEURL}/accessories/console/${**CONSOLE**}`, {
  headers: {
     "Content-Type": "application/json"
  }
const result = await response.json();
return result;
```

## Creating a new Accessory

```bash
const response = await fetch(`${BASEURL}/accessories`, {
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

const result = await response.json();
return result;
```

## Updating an Accessory By It's ID

```bash
const response = await fetch(`${BASEURL}/accessories/${**ACCESSORY-ID**}`, {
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

const result = await response.json();
return result;
```

## Deleting an Accessory By It's ID

```bash
const response = await fetch(`${BASEURL}/accessories/${**ACCESSORY-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

***
***

# Cart

## Creating a New Cart

```bash
const response = await fetch(`${BASEURL}/cart`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    orderId: 
    quantity:
    userId:
  })

const result = await response.json();
return result;
```

## Deleting a Cart by ID

```bash
const response = await fetch(`${BASEURL}/cart/${**CART-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Updating a Cart by ID

```bash
const response = await fetch(`${BASEURL}/cart/${**CART-ID**}`, {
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

const result = await response.json();
return result;
```

***
***

# Collectibles

## Getting All Collectibles

```bash
const response = await fetch(`${BASEURL}/collectibles`, {
  headers: {
     "Content-Type": "application/json"
  }
}

const result = await response.json();
return result;
```

## Creating a Collectible Listing

```bash
const response = await fetch(`${BASEURL}/collectibles`, {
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

const result = await response.json();
return result;
```

## Getting a Collectible by ID

```bash
const response = await fetch(`${BASEURL}/collectibles/${**COLLECTIBLE-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Updating a Collectible by ID

```bash
const response = await fetch(`${BASEURL}/collectibles/${**COLLECTIBLE-ID**}`, {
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

const result = await response.json();
return result;
```

## Getting a Collectible By Console

```bash
const response = await fetch(`${BASEURL}/collectibles/console/${**CONSOLE**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Deleting a Console by ID

```bash
const response = await fetch(`${BASEURL}/collectibles/${**COLLECTIBLE-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

***
***

# Consoles

## Getting All Consoles
```bash
const response = await fetch(`${BASEURL}/consoles`, {
  headers: {
     "Content-Type": "application/json"
  }
}

const result = await response.json();
return result;
```

## Creating a Console Listing

```bash
const response = await fetch(`${BASEURL}/consoles`, {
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

const result = await response.json();
return result;
```

## Getting a Console by ID

```bash
const response = await fetch(`${BASEURL}/consoles/${**CONSOLE-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Updating a Console Listing by ID

```bash
const response = await fetch(`${BASEURL}/consoles/${**CONSOLE-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    title: 
    description:
    price:
  })

const result = await response.json();
return result;
```

## Getting a Console By Year

```bash
const response = await fetch(`${BASEURL}/consoles/year/${**YEAR**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Deleting a Console by ID

```bash
const response = await fetch(`${BASEURL}/consoles/${**CONSOLE-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

***
***

# Games

## Getting All Games

```bash
const response = await fetch(`${BASEURL}/games`, {
  headers: {
     "Content-Type": "application/json"
  }
}

const result = await response.json();
return result;
```

## Creating a Game Listing

```bash
const response = await fetch(`${BASEURL}/games`, {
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

const result = await response.json();
return result;
```

## Getting a Game by ID

```bash
const response = await fetch(`${BASEURL}/games/${**GAME-ID**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Updating a Game by ID

```bash
const response = await fetch(`${BASEURL}/games/${**GAME-ID**}`, {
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

const result = await response.json();
return result;
```

## Getting a Game By Console

```bash
const response = await fetch(`${BASEURL}/games/console/${**CONSOLE**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Deleting a Game by ID

```bash
const response = await fetch(`${BASEURL}/games/${**GAME-ID**}`, {
  method: "DELETE"
  headers: {
    "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Getting a Game By Year

```bash
cpnst response = await fetch(`${BASEURL}/games/year/${**YEAR**}`, {
  headers: {
     "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

***
***

# Orders

## Getting All Orders

```bash
const response = await fetch(`${BASEURL}/order`, {
  headers: {
    "Content-Type": "application/json"
  }

const result = await response.json();
return result;
```

## Creating an Order

```bash
const response = await fetch(`${BASEURL}/order`, {
  method: "POST"
  headers: {
    "Content-Type": "application/json"
  }
  body: JSON.stringify({
    orderId: 
    status:
    cart:
  })

const result = await response.json();
return result;
```

## Updating an Order by ID

```bash
const response = await fetch(`${BASEURL}/order/${**ORDER-ID**}`, {
  method: "PATCH"
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    orderId: 
    status:
    cart:
  })

const result = await response.json();
return result;
```

***
***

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