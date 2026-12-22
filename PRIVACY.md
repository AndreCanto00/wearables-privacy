# Training and Recovery — Privacy Policy

Last updated: 22 December 2026

## Purpose and controller

Training and Recovery is a private, single-user training and recovery dashboard operated by its owner for personal use. It is not a public service for other WHOOP members.

## WHOOP access

With the owner's OAuth consent, the app requests access to physiological cycles, recovery measurements (including Recovery score, heart rate variability and resting heart rate), sleep records, and workout records (including activity type, time, duration and Strain). A scheduled connection also requests the `offline` scope so it can renew access without asking the owner to sign in each day. The app does not request the owner's profile or body measurements.

## Local authorization and former CSV import

The WHOOP API is the app's only WHOOP source. Manual CSV import was removed on 22 December 2026. The stored snapshot from the earlier CSV import was permanently deleted from the owner's private Firestore database on the same day.

The initial `offline` OAuth setup saved a refresh token in a private file on the owner's Mac with restricted permissions. After the owner approved the cloud transfer, that initial token was uploaded to Secret Manager and rotated by the sync job. The initial local file must not be used for further refreshes.

## Private cloud sync

The owner authorized storage of API data and separately approved the initial private cloud sync. The app stores the normalized fields needed for the dashboard in the owner's Google Cloud project `wearables-518014`, Firestore region `europe-west1`. OAuth client credentials and the rotating refresh token are kept in separate Secret Manager secrets in the same project. Only the WHOOP sync job can access them. The web dashboard remains restricted to the owner through Google Cloud IAP.

The first manual sync stored an API snapshot as a private candidate. After validating the historical matches, the owner activated that snapshot as the dashboard's WHOOP source. The private sync job is scheduled daily at 10:00 Europe/Rome; ordinary runs revisit the last 30 days and the first run of each month revisits the full history. The first scheduled run completed successfully on 20 December 2026. The app uses WHOOP identity to update records when WHOOP corrects them. Each sync stores a new snapshot. Earlier API snapshots are retained, and the app can return to the one replaced by the latest sync. API data, tokens, record IDs and health values are not published in source code, CI, application logs or portfolio demonstrations.

## Sharing, AI and deletion

WHOOP API data will not be shared with other users or sent to external AI providers. Public portfolio examples and AI benchmarks use synthetic data only.

As the only user, the owner has authorized two private uses of their own data:

- **Forecast.** The private dashboard applies a small, already trained regression model to the owner's heart rate variability history to estimate the value for the next night. It compares recent estimates with the measured values and shows the error to the owner. This runs inside the private Google Cloud service.
- **Personal model.** The owner may train and test small forecasting models on their own history, on their own computer. A personal model may run only in the private dashboard. The training data, the resulting model and its results are not published or shared.

The estimates are for personal information only and are not medical advice. Deleting the stored data also requires deleting any personal model made from it.

The owner can revoke the app's authorization in WHOOP. The sync job can be stopped, and stored API snapshots and token versions must be deleted if access ends. The deletion procedure for active and candidate API snapshots has been tested with synthetic data. It clears the active pointers before removing all API snapshots and token versions; the private web service then shows no WHOOP data.

To ask about this app or request deletion, [open a support issue](https://github.com/AndreCanto00/wearables-privacy/issues/new) without including health data or credentials. Because this app has one user, the owner can also delete the local setup token directly.
