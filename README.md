# Lab Pocket

Lab Pocket is the phone companion to [Early Retirement Lab](https://ruleof55lab.com/). It is for the Rule of 55 decisions people reopen away from the full calculators.

The application source is kept in a private repository. This public repository is the project write-up and screenshots.

## What it does

- Checks whether separation from the current employer is in the Rule of 55 age window, including the public-safety age-50 case
- Shows when an IRA rollover usually ends that access
- Sketches the years until 59½ with a no-growth bridge estimate
- Keeps a leave-at-55 checklist
- Links to the household tax planners, 72(t), ACA, IRMAA, and methodology pages on the lab site

The longer tax, healthcare, and Monte Carlo work stays on [ruleof55lab.com](https://ruleof55lab.com/). Lab Pocket does not reimplement those calculators.

## Informational purposes only

Lab Pocket is for informational purposes only. Figures are educational estimates. They are not tax, legal, investment, or financial advice. The notice appears before first use and stays in the banner on every screen.

Ages, balances, and checklist marks stay in the browser. There is no account, and the app does not send those numbers to a server.

## Screenshots

| First-use notice | Sample bridge sketch |
| --- | --- |
| ![First-use notice stating the app is for informational purposes only](screenshots/showcase-notice.png) | ![Sample case showing Rule of 55 verdicts and a bridge sketch to 59½](screenshots/showcase-sample.png) |

| Leave-at-55 checklist | Links to the full lab |
| --- | --- |
| ![Leave-at-55 checklist with one item marked](screenshots/showcase-checklist.png) | ![Lab screen linking to the full Early Retirement Lab calculators](screenshots/showcase-lab.png) |

## Built with

Next.js, TypeScript, and Tailwind CSS. Estimates run in the browser and are saved in local storage.
