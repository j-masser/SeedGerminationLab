# Seed germination: light vs dark

A class data collection page for a seed germination lab. Students pick their period (1–7) and enter how many seeds germinated in the Light and Dark dishes. The page shows class averages, totals per period, and a chi-square test for each period and for all periods combined. Data is stored in Cloud Firestore and updates live.

## Files

- `public/index.html`: the page
- `firestore.rules`: database security rules
- `firebase.json`: Firebase Hosting and Firestore settings

## Setup

1. In the [Firebase console](https://console.firebase.google.com), create a project.
2. **Build > Firestore Database > Create database.** Choose production mode and a location near you.
3. **Build > Authentication > Get started > Sign-in method:** turn on **Anonymous**.
4. The web app config for `seed-germination-lab` is already in `public/index.html`, and `.firebaserc` points the CLI at that project.
5. Install the Firebase CLI and deploy from this folder:

   ```bash
   npm install -g firebase-tools
   firebase login
   firebase deploy
   ```

   `firebase deploy` uploads the page to Firebase Hosting and applies `firestore.rules`. The command prints your site's address (`https://seed-germination-lab.web.app`).

## Managing data

- Students can delete only entries they submitted, from the same browser.
- To delete any entry or clear the class data, open **Firestore Database** in the Firebase console and delete documents in the `entries` collection.
- The web config values in `index.html` are not secret; the rules in `firestore.rules` control what visitors can do.
