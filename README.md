# Chalkline Gymnastics

A 3D gymnastics career simulator that runs in the browser. Play as a gymnast or a coach, from Level 1 to Level 10.

**Play:** https://cadeno5615.github.io/chalkline-gymnastics/

The game is in `index.html`. Progress saves in your browser, and an optional account keeps it in the cloud.

## Accounts

There is no server to run. The username and password make secret keys on the player's own device. Each save is encrypted, then copied to several free public storage servers (Nostr relays, listed in `accounts-config.js`). The password is never sent. Lost passwords can only be reset with the player's recovery code. Open `cloud-check.html` to see which storage servers are working.

This is a fan-made game. It is not affiliated with USA Gymnastics.
