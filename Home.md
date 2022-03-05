# Pokemon Go API

A Pokemon team manager API written in Go

## Basic Flow

Every route that interacts with the database, that is all `/user` and `/team` routes requires authentication. The authentication used in the project is a JWT sent in the `Authorization` http header, prefixed by the `Bearer:` tag.

Example: Get a user

```bash
curl -X GET \
     -H "Authorization: Bearer <your jwt token here>" \
     https://serdok-pokemon-go.ew.r.appspot.com/user/userName-1
```

**Why?** Because it allows me to control if the caller has the necessary rights to read or update the database. Nobody wants your neighbour to have access to your mailbox :^)

For this project, I used the Firebase Authentication, and allowed connexions through the following providers:

- Email and Password
- Google
- Anonymous
  
You can therefore choose to authenticate using the [Firebase SDK in your favorite language](https://firebase.google.com/docs/auth) or the [Firebase REST API](https://firebase.google.com/docs/reference/rest/auth) to authenticate and get a JWT token.

## Database

I decided to use the Firebase suite of tools to develop this project.
This therefore includes [Firestore](https://firebase.google.com/docs/firestore) which is a No-SQL document database, like MongoDB.
The architecture of the contents are as below:

```text
root
`-- /users
    |-- /{user name}
    |   |-- name
    |   |-- uid
    |   |-- provider
    |   |-- /teams
    |       `-- /{team id}
    |           |-- {team id}
    |           |-- {team name}
    |           `-- {team entries}
    `-- /{user name}
        |-- name
        |-- uid
        |-- provider
        |-- /teams
            |-- /{team id}
            |   |-- {team id}
            |   |-- {team name}
            |   `-- {team entries}
            `-- /{team id}
                |-- {team id}
                |-- {team name}
                `-- {team entries}
```

Each user is identified with its `name`.
We can attach a `uid` to this user to identify which person owns this user.
The `provider` field allows to define which method was used to create/own the user: it can be either `anonymous`, `email` or `google`.
So if the provider is `anonymous`, anyone can claim the user.

An example of a path to get a user is therefore `/users/{user name}`

For each user, the list of teams is defined as a firestore subdocument.
You can attach as many teams as you want, as long as their ids are unique

An example of a path to get a team of a user is `/users/{user name}/teams/{team id}`
