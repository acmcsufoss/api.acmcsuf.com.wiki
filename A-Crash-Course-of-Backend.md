Backend has a lot of moving parts that come together to manage data we send and retrieve from the client (you)!


***


Before we dive into what makes up a backend, we need to know what the backend actually deals with.

Ever wonder how your computer can load information from across the world? It starts with your computer sending something called a `request`. The server your `request` went to then return a `response`. Handling the `request` and `response` is the job of the backend.

<img width="1280" height="518" alt="image" src="https://github.com/user-attachments/assets/2b1bbdbc-1764-49a0-bb38-adc735716fc4" />


When we enter in a url to the browser, how does the server understand whether to display the resource vs update it? or delete it?

That is where request methods come in. 

## Request Methods

Assume we have a base URL:

`https://acmcsuf-login.com/api/account`

The HTTP **method** tells the server what action to perform on that resource.

---

### `GET` - Read data 
Retrieves information from the server without modifying anything. With this we can look at our account.

---

### `POST` - Upload data
Client uploads information to the server. With this we can upload our log in info to get into our account.

---

### `PUT` - Update data
Updates existing data on the server. This can be used if you want to update your password.

---

### `DELETE` - Delete data
Deletes data from the server. We use this when we want to delete our account.

---
Further elaboration will be when we get to API routes.

## Request Headers
Headers allow us to pass additional information to the server. For example, we can let the server know what version of HTTP we are using, how about what web browser you are using? Chrome? Firefox? Are you a user allowed to access a certain url?

## Requests Body
The body is where the client sends information to the server, for example we can send a json to update our username:
```json
{
  username: "gaballa",
  newusername: "hollidays#1fan"
}
```