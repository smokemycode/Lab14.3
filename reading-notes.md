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
- What could go wrong for the victim: The victim then ends up connected to the attacker's account. If the victim saves a card, files or private info and it lands in the attacker's account where the attacker can see it then the attacker can then use that info for their own doing.
- How `state` stops it: It ties the callback to the login that started it, so a code that shows up in a different browser fails. The app will make a random state which is saved in the user's session. When it is sent back it checks to make sure it matches the victim's session. The attacker's link carries the attacker's state, so it fails to match the victim's session.

## Redirect_URI Attacks

- Why the redirect check matters: If the check is missing or broken, an attacker can trick a victim into a login that sends the victim's code somewhere the attacker controls.
- Bad checks the article warns about: Checking only the domain, allowing subdomains, sub-paths or wildcards, and partial path matching.
- How an allowed page can still leak the code: Through redirect chaining when it forwards users to an attacker-controlled URL in a query parameter. Through referrer header leakage by allowing the loading of third party resources. Through client-side injection where malicious scripts can read the URL query and exfiltrate the authorization code or token.
- The fix: There are multiple fixes including enforcing exact string matching per-client allowlist and not using wildcards or partial matching, removing or fixing open redirects and pages with user-controlled content on any allowed domain.
- Other fixes (other attacks): Generating and validating unique state parameters and not accepting raw Access Tokens from user controlled parameters, and verifying the token's `client_id` matches the specific application.