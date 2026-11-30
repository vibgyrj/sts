# Team Issue Tracker Portal setup

The portal shares tickets between computers through Firebase Cloud Firestore. It does not depend on devices being on the same Wi-Fi/network. Host this page on a public HTTPS site (for example GitHub Pages) and configure the Firebase project once.

## One-time Firebase setup

1. In Firebase Console, open the `sts-git` project and register a Web App under Project settings → General → Your apps. Copy its `firebaseConfig`.
2. In `index.html`, replace the `firebaseConfig` values with the values from that web app, especially `appId` (it is currently a placeholder).
3. In Firebase Console → Authentication → Sign-in method, enable **Anonymous** sign-in. This lets portal visitors connect from separate devices without sharing a local browser session.
4. In Firebase Console → Firestore Database, create the database. Publish the contents of `firestore.rules` under the Firestore Rules tab.
5. Host the repository using GitHub Pages (Settings → Pages), then share the HTTPS site URL with your team. All visitors to that URL will see the same live ticket list.

## Access and security

This configuration is intentionally a simple shared team portal: anyone who can reach the site can anonymously view/create tickets and change ticket status. Firestore rules prevent anonymous users from deleting tickets or changing their descriptions, but anonymous sign-in does **not** prove a visitor's identity. Do not use this setup for confidential or sensitive issue data. For a private company-only portal, configure Google sign-in and update Firestore rules to allow only your organization/domain; do not make Firestore publicly readable/writable.

Screenshots are compressed in the browser and stored in ticket documents, with a limit of three per ticket. This avoids requiring Firebase Storage for small issue screenshots.
