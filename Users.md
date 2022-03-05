# Manage users

## Proprietary levels

I enabled anonymous login to allow non-proprietary data.
This means that while the user is logged-in as an anonymous user, anyone can claim the app data associated to the user name, provided they know it.
This covers the case when a user simply wants to visit say a website without interacting with it, or quickly create a team.

Go to [Pokemon Showdown](https://play.pokemonshowdown.com/) for an example of anonymous users: you can choose any name you want, but if said name is claimed, that is linked to a proper email, you need the credentials of the email linked.
This API tries to replicate this behaviour.

## Example of a user creation

If you need to create a user directly using Google or email/password provider, this step is easy: just call the `/user/create` route (POST) with the user data in the request body.
I am going to cover the case where the user was originally created as an anonymous one, and you want to link it to an email.

### Check if the user exists

You first need to check if the requested user name exists. If it does not exist, you are free to create it and directly link it to an email.

```bash
curl -X GET \
     -H "Authorization: Bearer JWT" \
     https://serdok-pokemon-go.ew.r.appspot.com/user/anass
```

### Update the user

If the previous request responded with a `200` code, the user exists.
You can then update the user to set the new uid and provider.
*You cannot update a user if the provider is not `anonymous`!*

```bash
curl -X PUT \
     -H "Authorization: Bearer JWT" \
     -d '{"name": "anass", "uid": "new-uid", "provider": "google"}' \
     https://serdok-pokemon-go.ew.r.appspot.com/user/update
```

At this point, from the point of view of the database, you have claimed the user "anass".
