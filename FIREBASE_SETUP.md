# MoneyWise – Firebase setup

The static site is hosted on Render. Authentication and shared data are provided by Firebase project `moneywise-85baa`.

## One-time Firebase Console setup

1. Open Firebase Console and select project `moneywise-85baa`.
2. In **Authentication → Sign-in method**, enable **Google**.
3. In **Authentication → Settings → Authorized domains**, confirm `moneywise-3myv.onrender.com` is listed.
4. In **Firestore Database**, create the database if it does not exist.

## Publish the security rules

The repository includes `firestore.rules` and `firebase.json`. From a trusted terminal with Firebase CLI installed and an authorized Firebase account, run:

```bash
firebase login
firebase use moneywise-85baa
firebase deploy --only firestore:rules
```

Do not leave the existing deny-all rules in place; the app will not be able to read or write until the new rules are published.

## Access model

- Any signed-in Google account can read shared purchase requests and submit a new request.
- Only the verified Google account `1005340030@ort.edu.gov.il` can approve/reject, edit prices, delete requests, and manage income/budget records.
- Budget/income records are readable only by the admin.
- Do not share Firebase service-account keys or private credentials.

## Existing data

This change switches the app from the previous Claude database adapter to Firestore. Existing records in that previous data store are not automatically migrated. Keep the previous deployment/source available until any needed records have been exported and checked.
