# Staff Scheduler

Free, client-only staff calendar and semimonthly payroll estimator. No backend or login. All employee data is stored **only in your browser's localStorage**, not in this public repository.

## Publish

In GitHub go to **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save**. The site address will normally be `https://1897.github.io/staff-scheduler/` once GitHub Pages finishes deployment.

## Import your December 2026 roster

Open the website, select **Backups → Import JSON backup** and choose the private `december-2026-private.json` included in your staff scheduler full package. The private roster file is intentionally excluded from this public repository. It contains 12 employees, two branches, December and early January shifts, cleaning markers and shift templates.

## Payroll

Choose 1–15 or 16–month-end. Default employee rates are zero; enter real rates before calculating gross pay. Scheduled shifts are **not** confirmed attendance. Disable 'Include planned shifts' for final payroll and mark completed shifts as Worked. Export backups before clearing browser data or switching devices.

No server-side storage, payroll deductions, or historical rate snapshots are provided in this prototype.