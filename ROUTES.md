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


