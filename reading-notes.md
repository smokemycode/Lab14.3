# OAuth Reading Notes

## The login flow ("Log in with GitHub")
1. User clicks "Log in with GitHub" on our app
2. Our app sends the user to GitHub with a `client_id`, a `redirect_uri` and a `state`.
3. User logs in on GitHub and clicks "Authorize".
4. GitHub sends the user back to our `redirect_uri` with a one-time `code` and the same `state`.
5. Our server trades the `code` (plus our secret) for an `access token`.
6. Our server uses the token to ask GitHub "who is this user?" and logs them in.

## CSRF + state
- What CSRF means here: Cross-Site Request Forgery is a fake request that comes from another site and makes your browser do something that you didn't tell it to do.
- How the attacker does it (steps): 
    1. The attacker starts a login on their own browser and gets a code tied to their own account.
    2. Then they trick the victim's browser into finishing the login with that code.
- What could go wrong for the victim: The victim then ends up connected to the attacker's account.
- How `state` stops it: It ties the callback to the login that started it, so a code that shows up in a different browser fails.

