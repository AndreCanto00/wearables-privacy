# Allenamento e recupero — Privacy Policy

Last updated: 19 December 2026

## Purpose and controller

Allenamento e recupero is a private, single-user training and recovery dashboard operated by its owner for personal use. It is not a public service for other WHOOP members.

## WHOOP access

With the owner's OAuth consent, the app requests access to physiological cycles, recovery measurements (including Recovery score, heart rate variability and resting heart rate), sleep records, and workout records (including activity type, time, duration and Strain). A scheduled connection also requests the `offline` scope so it can renew access without asking the owner to sign in each day. The app does not request the owner's profile or body measurements.

## Current verification

The initial API comparisons run on the owner's Mac against an existing CSV export. API responses and access tokens remain in memory during each comparison. The manual CSV import is a separate workflow and remains active.

If the owner starts the scheduled-connection setup, the OAuth refresh token is saved in a private file on the owner's Mac with restricted permissions. This setup does not upload the token or API data to the cloud. The owner can remove the file locally before cloud activation.

## Planned private cloud sync

The owner has authorized storage of API data for this private dashboard. Cloud sync will be activated only after a separate review. When activated, the app will store the normalized fields needed for the dashboard in the owner's Google Cloud project `wearables-518014`, Firestore region `europe-west1`. OAuth client credentials and the rotating refresh token will be kept in separate Secret Manager secrets in the same project. Only the WHOOP sync job will access them. The web dashboard remains restricted to the owner through Google Cloud IAP.

The app will update records by WHOOP identity when WHOOP corrects them. The CSV import will remain available during migration. The old CSV snapshot may be retained temporarily for rollback; its retention period will be set before activation. API data, tokens, record IDs and health values will not be published in source code, CI, application logs or portfolio demonstrations.

## Sharing, AI and deletion

WHOOP API data will not be shared with other users or used to develop, test, train or improve AI systems. Portfolio examples and AI benchmarks use synthetic data only.

The owner can revoke the app's authorization in WHOOP. The scheduled job can be stopped, and stored API snapshots and token versions must be deleted if access ends. The deletion procedure will be verified before cloud sync is activated.

To ask about this app or request deletion, [open a support issue](https://github.com/AndreCanto00/wearables-privacy/issues/new) without including health data or credentials. Because this app has one user, the owner can also delete the local setup token directly.
