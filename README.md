# HealthLink Access — MVP application

A responsive React + Firebase starter application based on the HealthLink Access project concept and the supplied presentation/profile materials.

## Included in this build

- Email/password registration and sign-in.
- Patient and community-volunteer self-registration.
- Patient overview dashboard.
- Medicine search against participating pharmacy listings.
- Patient medicine request submission and request history.
- Pharmacist inventory listing workflow (requires an administrator to approve/assign pharmacist role first).
- Patient medication schedule storage.
- Personal health-note/record storage.
- Approved healthcare professional directory.
- Separate placeholder workspaces for verified doctor and volunteer roles.
- Firestore security rules that prevent ordinary users from assigning themselves pharmacist, doctor or administrator roles.
- Firebase Hosting configuration.

## Important feature boundaries

This is a functional MVP codebase, not a certified clinical system. The following are not yet connected or enabled:

- AI assistant / clinical decision support. Do not use a general AI response as diagnosis, prescribing or dosage authorisation. Any AI integration needs a secured server-side endpoint, clinically reviewed content, safety testing and human escalation.
- Push notifications or SMS reminders. Reminder schedules are stored in Firestore, but automated alerts are not sent yet.
- Real-time pharmacy availability guarantees. Listings are only as current as the participating pharmacy's last update; patients must confirm directly.
- Medical-record file uploads, PDF export and offline synchronisation.
- Full provider onboarding/credential verification workflow and clinical messaging.
- Hausa translation/localisation.
- Payment, subscriptions or investor-facing analytics.

Do not advertise these items as live until implemented and tested.

## 1. Create Firebase project

1. Open Firebase Console and create a project owned by the organisation/project lead.
2. Add a Web App and copy its Firebase web configuration.
3. Enable **Authentication → Sign-in method → Email/Password**.
4. Create **Cloud Firestore** in production mode.
5. In Firestore Rules, publish the contents of `firestore.rules`.
6. Copy `.env.example` to `.env` and replace every `YOUR_...` value with the web app configuration. The supplied `.env` in this working package is already configured for the existing HealthLink Firebase project; do not publish it in a public source repository.

Firebase web configuration is intended for client applications, but it is not a substitute for security rules. Never place a Firebase service-account JSON, private key, OpenAI key or other secret in the `VITE_` variables.

## 2. Install and run locally

Requirements: Node.js 20 or later and npm.

```bash
npm install
cp .env.example .env
# edit .env with your Firebase web configuration
npm run dev
```

Open the local URL printed by Vite.

## 3. Build and deploy

```bash
npm run build
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy --only firestore:rules,hosting
```

The Firebase project selected by `firebase use --add` must be the same project used in `.env`.

## 4. Approving healthcare professionals

For safety, public sign-up only permits `patient` and `volunteer` roles. A user must not be able to self-declare as a pharmacist or doctor.

For a controlled pilot, the project administrator should:

1. Verify the provider's identity, current professional registration/licence and scope of practice outside the app.
2. In Firestore, update that user's `/users/{uid}` document with `role: "pharmacist"` or `role: "doctor"`, `status: "active"`, and any approved profile fields.
3. Add an approved directory record under `/providerDirectory/{id}` with `approved: true`, `name`, `profession`, `specialty`, `location` and an appropriate public contact method.
4. Review permissions and privacy arrangements before enabling patient-specific clinical workflows.

Create the first administrator account through Firebase Authentication, then set its `/users/{uid}` Firestore document to `role: "admin"` and `status: "active"` using the Firebase Console. Protect that account with a strong unique password and multi-factor authentication where available. Do not expose admin credentials.

## 5. Data collections

- `users`: user profile and role.
- `inventory`: pharmacy listings.
- `medicineRequests`: patient requests and status. In this release, only the submitting patient and an administrator can read them; pharmacist access is intentionally disabled until a pharmacy-assignment workflow is implemented.
- `reminders`: personal medicine schedules.
- `healthRecords`: personal health notes.
- `providerDirectory`: approved public provider profiles.
- `providerApplications`: future provider verification workflow.

## 6. Before real-world use

- Complete a privacy impact assessment and publish a clear privacy notice and terms of use.
- Review compliance with applicable Nigerian data-protection and health-professional requirements.
- Use least-privilege access, backups, audit logging, incident response and account recovery.
- Have all medicine information clinically reviewed and sourced.
- Conduct security testing and user acceptance testing with a small, supervised pilot.
- Do not store patient-identifiable clinical records until security, consent, retention and access policies have been approved.

## Project contact

Ahmad Adamu Muhammad  
Founder, HealthLink Access  
Faculty of Pharmaceutical Sciences, Gombe State University  
Email: amadyfagujy@gmail.com

## Existing medicine library integration

This version reads the existing `drugs` collection without changing or migrating its documents. It uses the current field names (`drugName`, `class`, `indications`, `dosage`, `ha_indications`, `ha_dosage`, `sideEffects`, `contraindications`, `interactions`, `pregnancyUse`, `pharmacokinetics`, `storage`, and `verified`). Search supports medicine name, class, and indication. The medicine information view includes an English/Hausa toggle and displays the `verified` flag as a database status only; it is not independent proof of clinical review.

The included Firestore rules permit authenticated users to read `drugs` and reserve create/update/delete permissions for an active administrator. Patient requests are private to the patient and administrators. Pharmacists cannot read all patient requests in this release. Before publishing, compare these rules with the live rules in Firebase Console and save a backup. Do not publish without checking the live project and testing representative patient, pharmacist and administrator accounts.
