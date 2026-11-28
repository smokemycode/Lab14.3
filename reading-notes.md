# OAuth Reading Notes

## The login flow ("Log in with GitHub")
1. User clicks "Log in with GitHub" on our app
2. Our app sends the user to GitHub with a `client_id`, a `redirect_uri` and a `state`.
3. User logs in on GitHub and clicks "Authorize".
4. GitHub sends the user back to our `redirect_uri` with a one-time `code` and the same `state`.
5. Our server trades the `code` (plus our secret) for an `access token`.
6. Our server uses the token to ask GitHub "who is this user?" and logs them in.