Backend has a lot of moving parts that come together to manage data we send and retrieve from the client (you)!


***


Before we dive into what makes up a backend, we need to know what the backend actually deals with.

Ever wonder how your computer can load information from across the world? It starts with your computer sending something called a `request`. The server your `request` went to then return a `response`. Handling the `request` and `response` is the job of the backend.

<img width="1280" height="518" alt="image" src="https://github.com/user-attachments/assets/2b1bbdbc-1764-49a0-bb38-adc735716fc4" />

# URL

First, let’s talk about the URL. As you may know, a URL is the key to finding any resource on the web. Whether you want to Google something or doom scroll short form content, everything starts with a URL.

A URL can be broken down into **up to six components**, some of which are optional.

A URL is constructed as follows:

`[scheme:][//[userinfo@]host][/]path[?query][#fragment]`

Lets take an example url: `https://user:pass@example.com:443/search?q=cats#results`

---
`Scheme` - https: 

A scheme indicates what protocol a browser should use to fetch the resource, here we use HTTPS, it is the most common. [However there exists a lot more!](https://en.wikipedia.org/wiki/List_of_URI_schemes)

---
`User info` - user:pass@ 

An optional field where the user credential can be embedded into the URL. This field is usually avoided since it caries a serious security risk (attackers being able to read the URL!!!!).

---

`Host` - example.com:443 

Good old host. This is the domain, and where your URL tells the `request` to go.

---

`Path` - /search

Path is a **VERY** useful part of the URL that specifies where to find a resource/file on the site. This will serve a very important part in working with the backend, more information in the routing section.

---
`Query` - ?q=cats

Query is also a very essential part of backend, it allows us to tell the backend to retrieve the data in a very specific way. Most commonly for filtering, sorting, pagination, and searching. like in our example URL we search for cats.

---
`Fragment` - #results  

The fragment is used only by the client (usually the browser) to navigate within a page. Try adding `#request` to the end of the current URL you are on right now!!

# Request

When we enter in a url to the browser, how does the server understand whether to display the resource vs update it? or delete it?

That is where `request` methods come in. 

## Request Methods

Assume we have a base URL:

`https://acmcsuf-login.com/api/account`

The HTTP **method** tells the server what action to perform on that resource.

---

`GET` - Read data. 
Retrieves information from the server without modifying anything. With this we can look at our account.

---

`POST` - Upload data.
Client uploads information to the server. With this we can upload our log in info to get into our account.

---

`PUT` - Update data.
Updates existing data on the server. This can be used if you want to update your password.

---

`DELETE` - Delete data.
Deletes data from the server. We use this when we want to delete our account.

---
Further elaboration will be when we get to API routes.

## Request Headers
Headers allow us to pass additional information to the server. For example, we can let the server know what version of HTTP we are using, how about what web browser you are using? Chrome? Firefox? Are you a user allowed to access a certain url?

## Requests Body
The body is where the client sends information to the server, for example we can send a json to update our username:
```json
{
  "username": "gaballa",
  "newusername": "hollidays#1fan"
}
```
Note: In practice, it is most common to send a body with `POST` and `PUT`.


# Response

The `response` is what the server sends back to us. It is composed of several parts.

## Response Status Code

How do we know what happened to our data we asked the server for? The `request` kindly tells us with its status code.

---

`1XX` - Processing.
The `request` is still in the middle of processing at this point in time.

---

`2XX` - Success.
This means the `request` was okay and was processed with no errors, usually the one that puts a smile on your face.

---

`3XX` - Redirection.
This means the client had to take an extra step when completing the `request`, such as redirecting the `request` to a new url.

---

`4XX` - Client Error.
This means the client sent a bad `request` that could not be fulfilled. (Typically when the client inputs a wrong url or is unauthorized)

---

`5XX` - Server Error.
This mean something went wrong on the server side, for example the backend was not able to grab a user from the database for some reason.

---

## Response Headers
Similarly like `request` headers, the server can also apply headers to its `response` to tell the client more information, such as if the `request` was compressed, what kind of content we are receiving (json, html, xml, etc..), passing cookies to the client, and much more.

## Response Body
Same as `request`'s body, except the server is now sending us data, for example when going to acmcsuf.com, we the client receive a `response` with a body that contains html like so:
```html
<!doctype html>
<html lang="en" data-theme="">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="./favicon.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <link rel="manifest" crossorigin="use-credentials" href="/manifest.json" />
    <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
    <link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png" />
    <link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png" />
    <link rel="mask-icon" href="/safari-pinned-tab.svg" color="#000000" />
    <link rel="shortcut icon" href="/favicon.ico" />
    <meta name="msapplication-TileColor" content="#000000" />
    <meta name="msapplication-config" content="/browserconfig.xml" />
    <meta name="theme-color" content="#000" />

    <link rel="stylesheet" href="/global.css" />
     etc...
```
That's how we can see other pages on the internet!

---

# Intro to Backend

Our objective with a backend is to take the user's `request`, and return the proper information information back to them in the form of a `response`, that's about the gist of it...

What you thought that was it? nonono, we also have to deal with security, ensuring data integrity, micro services, and more. But trust me, it's fun! (and if you are not convinced, you can cope with the fact that there is a huge bag that comes with backend engineering, furthermore full stack engineering :D )

There are three universal parts to a backend:
* The API (How the client can access the backend, and what to do once accessed)
* Models (This is where we define the data that we store and retrieve)
* The Database (Where our data is stored)


## The API
The API can be broken down into four parts. 
* Routes
* Handlers
* Services
* Middlewares


---

### Routes
A route is a path we define in the url.

Lets start with an example url `https://acmcsuf.com`

Now let's add a path where we can manage board members. Here is an example in go (ignore mux for now):
```go

func boardRouter() *http.ServerMux {
  mux := http.NewServeMux()

  mux.HandleFunc("GET /board/", handler.GetBoardHandler)
  mux.HandleFunc("POST /board/", handler.PostBoardHandler)

  mux.HandleFunc("GET /board/{id}", handler.GetOneBoardHandler)
}
```

Here we have defined `https://acmcsuf.com/board` and `https://acmcsuf.com/board/{id}`. Our client can then send a `request` to GET and POST board members. With the GET that comes with an id, you can `request` to grab a specific board member. You may notice that the HandleFunc function has a second parameter, handler.xBoardHandler. This is the function that handle's the path's logic, more in Handlers section. 

---

### Handlers
A Handler is a function that handles path logic. Let's take handler.GetBoardHandler from our previous example in Routes.

First, handlers are usually in their own directory, that is why we call GetBoardHandler from handler module. We usually keep handlers minimal and offload all the logic to the `Services`. So here, when our function gets called but the user going to `GET /board` this is what happens:

```go
package handler

import(
  "net/http"
  "encoding/json"
  
  "acmcsuf/internal/models"
  "acmcsuf/internal/api/services"
)

func GetBoardHandler(w http.ResponseWritter, r *http.Request,) {
	var board []models.Board
	
        // Passing on our board slice to write too and request to read from.
	boardList, count, err := services.GetBoardFromDB(board, r)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Making and writing a response back to our client.
	response := struct {
		Status   string           `json:"status"`
		Count    int              `json:"count"`
		Data     []models.Board   `json:"data"`
	}{
		Status:   "success",
		Count:    count,
		Data:     boardList,
	}

	// Here we let the client know they will be receiving a json
	// Afterwards we encode our response to the response writter.
	w.Header().Set("content-type", "application/json")
	json.NewEncoder(w).Encode(response)
}



```

---

### Services
A Service is where all of our logic is dealt with.

In this function, we will call the database to provide us with our board members. We then create an array of students to give to our client. That we pass back to the handler to write to the response.

---

### Middlewares

Middlewares are where we deal with most of our security in regards to our `request` and `response`. Here we are usually *reading* `requests` and *writing* to response. Middlewares are usually applied to routes themselves, and yes, you can apply a specific middleware to a specific route, this is a very common practice when authenticating the client to make sure a regular user doesn't access a route they are not allowed in. It wouldn't be very good if anyone could access a delete route for our board members.



Here are a list of common middleware functionality:
* Applying CORS
* Sanitizing `response`
* Compressing
* Authentication
* Rate limiting


## Models

Models represent the structure of the data your backend works with.

A model is essentially a blueprint that defines:
- What data exists
- What type each field is
- What rules that data must follow

For example, if your backend manages users, you might have a User model that defines:
- `id`
- `username`
- `email`
- `passwordHash`
- `createdAt`

Models do **not** handle HTTP `requests` and do **not** communicate directly with the client.  
Instead, they are used internally by the backend to ensure data stays consistent and predictable.

---

## The Database

The database is where the backend stores data permanently.

Whenever the backend needs to:
- Save a new user
- Retrieve account information
- Update a password
- Delete a record

It interacts with the database.

The database's only job is to do the following operations on the data:
- Create
- Read
- Update
- Delete (CRUD)
All based on what we ask it to do in the backend, usually in the handler functions.

Common types of databases include:
- **Relational databases** (PostgreSQL, MySQL, SQLite)
- **NoSQL databases** (MongoDB, Redis)

Each has tradeoffs, but they all serve the same core purpose: reliable data storage.

---

# Other Things

When working with backends, you might see more directories, such as one dedicated to a custom CLI or a utility directory for commonly used code across the codebase. Every backend is a little different but I hope this little crash course helps to serve you well! Have fun and happy coding!
