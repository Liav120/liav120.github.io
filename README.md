# ChaTTy on the web

The page that opens when somebody taps an invitation to a ChaTTy group and the app does not open by
itself. It has a button for the app, and says how to get it.

* `join/index.html`: the page, in English and Hebrew. An invitation is behind the `#` of the link,
  which browsers do not send to the server. The page loads nothing else and stores nothing.
* `app/index.html`: where the app sends friends who have an older version, in English and Hebrew. It has the
  APK and the steps to install it.
* `app/version.json`: the newest version. ChaTTy reads it from version 1.5 on and asks its user to update if
  `code` is higher than its own. **Change it last**, when the new APK and the page are ready.
* `app/ChaTTy-<version>.apk`: the newest APK, and only that one. It is signed with ChaTTy's own key.
* `.well-known/assetlinks.json`: lets Android open these links in the app. It holds the fingerprint
  of the app's certificate, which is public. **No key or password belongs in this repository.**
* `.nojekyll`: without it, GitHub would leave out the folder `.well-known`.
