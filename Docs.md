# Documenting my journey

# Client Contact Form
Clients will fill out a form for contact with a title, message, and email.

## Backend Response
The backend will respond with a message telling the user what they did wrong or if the message might seem like spam.  If the backend sees it as spam, it will request the user to submit another form.

### Response
```json
{
    "message": "some message"
}
```

![diagram](https://github.com/Qinbeans/qinbeans.net/blob/main/docs/client/client.drawio.png)

## Dealing with spam
The backend will sift through each incoming message and increment into one of the following counters: Spam, Unknown, and Accepted.  If it is accepted, the message will be logged and sent to me at the end of the day vie Email.

## Admin
The admin form would take in a username and token.

### Token(Login) Generation
The token would be generated at startup of the backend.  This token should not be confused with the request token.

#### Login
- Username
- Token

### Resulting Response
The backend sends a JSON back in and the frontend has to unmarshal it to retrieve the token.  The token is different from the login token and is used as a session token.

#### Response
```json
{
    "token": "d3474044-17c8-4ded-969c-f0bbfe708b10",
    "message": "success"
}
```

## Blog Form
Each new blog requires a title and message.  There's an optional image used as a background for the blog.

### Structure for viewing
The backend will be queried for blogs (~4 blogs per full height window).  This means the buffer will hold and increment by 4, keeping traffic to the backend to a minimal.

#### Query
```json
{
    "token": "d3474044-17c8-4ded-969c-f0bbfe708b10",
    "query": "SELECT * FROM users WHERE id = 1"
}
```

#### Result
```json
{
    "results": [
        {
            "id": "d3474044-17c8-4ded-969c-f0bbfe708b10",
            "title": "title",
            "content": "content",
            "date": "2006-01-02 15:04:05",
            "img": "<raw bytes for image>"
        }
    ],
    "message": "some message"
}
```

![interconnect](https://github.com/Qinbeans/qinbeans.net/blob/main/docs/admin/interconnect.png)