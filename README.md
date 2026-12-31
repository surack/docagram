# Docagram (MVP)

> **"YouTube for Study Notes"** — A mobile platform where students share notes online, build a following, and earn ad revenue whenever other students view their notes. Includes **Docagram Affiliate**, a companion app that lets users without their own notes earn a share of revenue by sharing other creators' notes.

![Status](https://img.shields.io/badge/status-archived--mvp-orange)
![Platform](https://img.shields.io/badge/platform-Android-green)
![Built%20With](https://img.shields.io/badge/built%20with-Niotron%20%7C%20Firebase%20%7C%20Google%20Sheets-blue)

---

## Overview

**Docagram** solves a simple student problem: good study notes are hard to find, and students who spend hours creating them have no easy way to reach a wider audience or earn from their effort.

To expand reach and let non-creators participate in the ecosystem, the project also includes **Docagram Affiliate** — a companion affiliate app where users who do not have their own notes can share existing uploaded notes using their unique ID and earn a fraction of the generated ad revenue.

This MVP was **solely designed, built, tested, and iterated by one developer** from initial market research through four rounds of user-feedback-driven redesigns.

## Current Status

**Project Status:** Discontinued / Not released to the public (MVP archived).  
After validating the core workflow through a pre-development student survey and 4 iteration cycles with selected test users, public launch was paused due to **funding constraints** for full-scale development, hosting, and ad-network compliance.

---

## Key Features (Working in MVP)

### 1. Docagram (Creator & Viewer App)
* **Note Sharing & Viewing:** Students can upload/share study notes online and browse notes from other contributors.
* **Creator Follow & Notifications:** Users can follow note creators and receive notifications whenever new notes are posted (similar to YouTube subscriptions).
* **Monetization Model (AdMob & Meta Ads):** Ads are displayed while viewing notes, designed to share generated revenue with eligible creators.
* **Eligibility Threshold:** A creator monetisation policy inspired by YouTube:
  * **100 followers**
  * **10,000 total note views**
* **Authentication & Real-Time Updates:** User login, profiles, and live state updates powered by Firebase.
* **Deep Linking:** Custom-built deep link extension allowing direct navigation to specific notes/profiles via shared links.

### 2. Docagram Affiliate (Companion Affiliate App)
* **Share Without Creating:** Users who do not have their own study notes can browse uploaded notes and share them externally using their **unique affiliate ID**.
* **Revenue-Share Tracking:** Drives additional views to creators while awarding the referrer a small fraction of the ad revenue generated through their shared links.

---

## Research & Iteration History

This MVP was built around real student feedback rather than assumptions:

1. **Market Research (Pre-Development):** Conducted a targeted student survey before starting development to validate demand, note-sharing habits, and willingness to monetise through ads.
2. **4× Feedback-Driven Iterations:** Shared early builds with selected users and modified the app **four times** based on their feedback covering UI flow, usability, and core features.

---

## Tech Stack & Architecture

Designed to keep v1 costs minimal while still validating real authentication, real-time updates, ad integration, affiliate attribution, and deep linking:

| Layer | Technology | Role |
|---|---|---|
| **Mobile Apps** | **Niotron** (Block-based Android builder) | UI, client logic, and ad integration for both **Docagram** and **Docagram Affiliate** |
| **Custom Extension** | **Niotron IDE** (Custom Java extension) | Deep linking support built specifically for note & affiliate link routing |
| **Authentication** | **Firebase Authentication** | User sign-up, login, and session handling |
| **Real-Time Data** | **Firebase Realtime Database** | Live counters, follow states, and notifications |
| **Primary Data Store & Backend** | **Google Sheets + Google Apps Script** | Lightweight database and API layer for note records, metadata, and affiliate ID tracking |
| **Ad Networks** | **Google AdMob & Meta Audience Network** | In-app ad serving for the creator and affiliate monetisation flow |

---

## Technical Trade-Offs (Why This Stack?)

* **Google Sheets + Apps Script instead of a dedicated backend:** Kept infrastructure cost near zero during MVP validation while making it easy to inspect and modify data during early user testing.
* **Niotron + Custom Deep Link Extension:** Enabled rapid visual prototyping and 4 fast feedback-driven redesigns while still supporting custom native functionality (including direct note and referral routing) where block-based tools fell short.
* **Separate Affiliate App (Docagram Affiliate):** Kept the core creator/viewer experience in Docagram uncluttered while testing a viral referral loop for non-creator students.

---

## Known Limitations / Out of Scope for v1

* **Not publicly deployed:** Requires funding for scalable backend migration, dedicated cloud storage, and production ad-network compliance.
* **Scalability:** Google Sheets + Apps Script works for small MVP test cohorts but would need migration to Firestore/PostgreSQL for public scale.
* **Automated Payouts:** Monetisation eligibility tracking (100 followers / 10,000 views) and affiliate revenue-share logic are modelled in the MVP; automated bank/UPI payouts were deferred beyond v1.

---

## Project Structure & Preview

*(Adjust folder names to match what you upload to GitHub.)*

```text
├── docagram/            # Core creator & viewer app files / notes
├── docagram-affiliate/  # Companion affiliate app files / notes
├── extensions/          # Custom deep link extension (Niotron IDE)
├── docs/                # Survey summary, feedback notes, architecture
├── screenshots/         # UI & flow screenshots for both apps
└── README.md
