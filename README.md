# MediCollect

MediCollect is a medical waste management **Progressive Web App (PWA)** built with React, TypeScript, Vite, and Firebase. It helps healthcare facilities and waste collectors log waste, monitor bins, manage pickup schedules, view segregation guides, track manifests, and report incidents—all from a mobile-friendly interface that can be installed directly onto a phone's home screen.

---

## Features

* **Authentication:** Splash screen, Login, Sign Up, and Forgot Password flows (`src/components/medi/AuthScreens.tsx`).
* **Waste Logging & Bin Monitoring:** Log medical waste details, scan bins, and monitor fill levels (`LogWasteModal.tsx`, `BinMonitorView.tsx`).
* **Segregation Guide:** Reference rules and categories for proper medical waste segregation (`SegregationGuideView.tsx`, `src/data/segregationRules.ts`).
* **Pickups & GPS Tracking:** Schedule pickups, request collections, view GPS tracking, and call collectors (`PickupScheduleView.tsx`, `WorkflowScreens.tsx`).
* **Manifests & History:** View collection manifests, activity history, notifications, and facilities.
* **Incident Reporting:** Report delayed collections, sharps injuries, and other incidents.
* **PWA Support:** Installable on Android and iOS home screens via browser prompt or the in-app install button (`PWAInstallButton.tsx`, `usePWAInstall.ts`).

---

## Tech Stack

* **Frontend:** React, TypeScript, HTML, CSS
* **Build Tool:** Vite (`vite.config.ts`)
* **Backend & Database:** Firebase / Firestore (`src/firebase.ts`, `firestore.rules`)
* **Mobile / Offline:** Progressive Web App (`vite-plugin-pwa`)

---

## Getting Started (Local Development)

### Prerequisites
* [Node.js](https://nodejs.org/) (v18 or newer recommended)
* npm

### Installation & Run
1. Clone the repository and open the project folder:
   ```bash
   git clone https://github.com/hello2rajk-spec/Medi-Collect.git
   cd Medi-Collect
   ```

2. Install dependencies:
   ```bash
   npm install --legacy-peer-deps
   ```
   *(The `--legacy-peer-deps` flag resolves peer dependency version mismatches with Vite/TypeScript.)*

3. Configure environment variables:
   * Copy `.env.example` to `.env` and fill in your Firebase/API credentials if required.

4. Start the development server:
   ```bash
   npm run dev
   ```
   Open the local URL shown in your terminal (typically `http://localhost:3000/`).

### Production Build
```bash
npm run build
```
The compiled static files will be generated in the `dist/` directory.

---

## Deploying to Render (Free Static Site)

1. Push this repository to GitHub.
2. In [Render](https://render.com), click **New +** → **Static Site**.
3. Connect your `Medi-Collect` repository and select the `main` branch.
4. Use these settings:
   * **Build Command:** `npm install --legacy-peer-deps && npm run build`
   * **Publish Directory:** `dist`
5. Add any required environment variables from `.env.example` under **Environment**.
6. Deploy the site.
7. Under **Redirects/Rewrites**, add a rule to prevent 404 errors on refresh:
   * **Source:** `/*`
   * **Destination:** `/index.html`
   * **Action:** `Rewrite`
8. *(Optional for Auth)* Add your `.onrender.com` domain to **Authorized domains** in the Firebase Console under **Authentication → Settings**.

---

## Installing on Your Phone

Open the live deployed URL in **Chrome (Android)** or **Safari (iPhone)**, then tap the in-app **Install** button or use your browser's **Add to Home Screen** option.

---

## Project Structure

```text
MediCollect/
├── public/                 # PWA icons & UI screen assets (public/assets/aistudio/)
├── src/
│   ├── components/         # Core feature views (BinMonitor, LogWaste, Manifests, Pickups, etc.)
│   │   └── medi/           # Auth, Main, and Workflow UI screens
│   ├── data/               # App data and segregation rules
│   ├── hooks/              # Custom React hooks (usePWAInstall)
│   ├── services/           # Firebase / waste service logic
│   ├── types/              # TypeScript type definitions
│   ├── App.tsx             # Root application component
│   ├── firebase.ts         # Firebase initialization
│   └── main.tsx            # Entry point
├── firestore.rules         # Firestore security rules
├── index.html              # HTML entry page
├── package.json            # Dependencies & scripts
└── vite.config.ts          # Vite & PWA configuration
```