# ChaTTy invitations

The page that opens when somebody taps an invitation to a ChaTTy group or to a private chat, and the
app does not open by itself. It has a button for the app, and says how to get it.

* `join/index.html`: the page, in English and Hebrew. An invitation is behind the `#` of the link,
  which browsers do not send to the server. `#<address>/<code>` is for a group,
  `#friend/<address>/<code>` for a private chat. The page loads nothing else and stores nothing.
* `.well-known/assetlinks.json`: lets Android open these links in the app. It holds the fingerprint
  of the app's certificate, which is public. **No key or password belongs in this repository.**
* `.nojekyll`: without it, GitHub would leave out the folder `.well-known`.
