# Firebase Emulator REST API

As explained in the [README](https://github.com/Serdok/pokemon-go), you can run the server using the firebase emulator suite.
To do so, you just need to run `docker-compose up` in your favorite terminal.
This will launch two docker containers:

- The Firebase Auth and Firestore emulators following the hosts and ports in [firebase.json](https://github.com/Serdok/pokemon-go/blob/trunk/firebase.json)
- The API server itself, taking the first available port

This case is a bit special since we need to retreive a token when logging-in or signing in.
This is only available using the Firebase REST API and not the emulator UI.

## Create users

Sign Up

```bash
curl --location --request POST 'http://localhost:9099/identitytoolkit.googleapis.com/v1/accounts:signUp?key=pokemon-go' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "test@example.com",
    "password": "password",
    "returnSecureToken": true
}'
```

Sign In using email/password

```bash
curl --location --request POST 'http://localhost:9099/identitytoolkit.googleapis.com/v1/accounts:signIn?key=pokemon-go' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "test@example.com",
    "password": "password",
    "returnSecureToken": true
}'
```

Sign In anonymously

```bash
curl --location --request POST 'http://localhost:9099/identitytoolkit.googleapis.com/v1/accounts:signUp?key=pokemon-go' \
--header 'Content-Type: application/json' \
--data-raw '{
    "returnSecureToken": true
}'
```

## Other operations

All the other operations can be managed through the [emulator ui](http://localhost:4000) provided the emulators are running.