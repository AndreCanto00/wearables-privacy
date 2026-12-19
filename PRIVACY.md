# Allenamento e recupero — Privacy Policy

Last updated: 18 December 2026

## Purpose and controller

Allenamento e recupero is a private, single-user training and recovery dashboard operated by its owner for personal use. This page describes the planned read-only connection to the owner's wearable account. It is not a public service for other members.

## Data accessed

With the member's OAuth consent, the app requests only physiological cycles, recovery measurements (including Recovery score, heart rate variability and resting heart rate), sleep records, and workout records (including activity type, time, duration and Strain). It does not request the member's profile or body measurements.

## Initial verification and storage

During API verification, the app will first read a limited sample and may then read the period already represented in the owner's existing CSV export to check historical coverage. These read-only comparisons run on the owner's Mac. API responses and OAuth tokens remain in memory during each test and will not be published in source code, CI, logs or portfolio demonstrations. The app will not upload data obtained through this API to its cloud dashboard during this verification. Tokens used for the verification will be discarded when each test ends.

The dashboard's existing manual CSV import is a separate workflow. Any later change to API-based cloud storage or retention will require an updated policy and a separate review before activation.

## Sharing and AI

API data will not be shared with other users or used to train, develop, test or improve an AI system. Portfolio examples and AI benchmarks use synthetic data only.

## Control and requests

The member can revoke the app's authorization in the wearable provider's app. To ask about the data accessed during the verification or request deletion, [open a support issue](https://github.com/AndreCanto00/wearables-privacy/issues/new) without including health data or credentials. Because this app has one user, the owner can also delete the local test data and tokens directly.

This policy will be updated before the app changes its data access or storage practices.
