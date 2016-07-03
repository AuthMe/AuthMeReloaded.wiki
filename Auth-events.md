List of events, happenings that are relevant for AuthMe.


## Join event
**Description:** Player connects to the server

**Possible origin:** Player literally joins the server, bungeecord :question:

**Activities:** Checks: valid name, antibot, kick for unregistered, account restriction, account unrestriction, name casing if registered, country, single session, if full & vip; create PlayerData object. Apply blind effect. Teleport to spawn / firstspawn. Hide inventory.

## Register event
**Description:** Player issues a valid /register command

**Possible origin:** /register or /authme register, API call

**Activities:** Check password/email confirmation, check valid & allowed password/email. Register account. Log in if configured or send mail. Kick if configured / admin-registered.

## Login event
**Description:** A request to log in a user

**Possible origin:** /login, /authme forcelogin, active session (forwarded from join event), API call

**Activities:** If not forced: check credentials against database / failed login -> captcha, temp ban manager. If successful: perform teleportation, restore PlayerData info, restore inventory.

## Unregister event

## Logout event

## Quit event
**Description:** player quits the server

**Possible origin:** Player literally exits the server, Bungeecord :question:

**Activities:** Restore player properties from PlayerData