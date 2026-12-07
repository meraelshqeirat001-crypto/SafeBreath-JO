# SafeBreath | نَفَس آمن

Arabic/English educational PWA prototype for caregivers of school-age children with asthma.

## Deploy to GitHub Pages
1. Create a public GitHub repository named `SafeBreath-JO` (or your preferred name).
2. Upload all files and folders in this ZIP to the repository root (not the ZIP itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for deployment and open the Pages URL. Use HTTPS for service-worker/offline support.

## Features
- Arabic/English toggle.
- Emergency danger-sign guide and `tel:911` action.
- Emergency response steps and simple elapsed-time timer (not a dosing scheduler).
- Inhaler + spacer educational steps.
- Green/yellow/red asthma action-plan education.
- Fictional sample child profile and local daily symptom log.
- JSON export and local data deletion.
- School caregiver guidance, APA-style references, PWA manifest and service worker.

## Safety boundaries
This is an educational prototype, not a medical device, diagnostic tool, prescription, or emergency service. It does not calculate doses. Follow the child's individualized written asthma action plan and clinician instructions. Call emergency services immediately for danger signs. The app's `tel:911` link uses Jordan's unified emergency number; verify local emergency arrangements if deployed elsewhere.

## Privacy
No account, analytics, cloud database, or server upload is implemented. Profile notes and logs are stored in this browser/device using `localStorage`. Anyone with access to the same browser profile may be able to view them. Avoid entering sensitive personal or medical information. Clearing browser data may erase records. Use Export to save a backup before changing devices.

## References
- Global Initiative for Asthma. (2026). *Global strategy for asthma management and prevention*. https://ginasthma.org/2026-gina-strategy-report/
- National Health Service. (n.d.). *Asthma*. https://www.nhs.uk/conditions/asthma/
- Centers for Disease Control and Prevention. (n.d.). *Asthma action plan*. https://www.cdc.gov/asthma/action-plan/
- American Lung Association. (n.d.). *How to use a metered-dose inhaler with a valved holding chamber and mask*. https://www.lung.org/lung-health-diseases/lung-disease-lookup/asthma/treatment/devices/metered-dose-inhaler

## Attribution
Illustrative CSS artwork is original to this prototype. The child profile is fictional. No real patient images or personal records are included.
