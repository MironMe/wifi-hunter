# WIFI HUNTER

A retro terminal-style, browser-based defensive Wi-Fi security education dashboard. This is a static site: it requires no Python server, dependencies, API keys, or build step.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a current desktop or mobile browser. Alternatively, serve the repository root with any static file server, for example:
   ```sh
   python -m http.server 8000
   ```
   Then open <http://localhost:8000>.

All application logic runs in the browser. There are no external scripts, telemetry, cookies, or backend requests.

## Publish with GitHub Pages

The site entry point is the root-level, case-sensitive `index.html` on the `main` branch.

1. Open **MironMe/wifi-hunter → Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish. The project site URL should be <https://mironme.github.io/wifi-hunter/> (GitHub may take a few minutes to publish a first deployment).
5. If the URL still returns 404, inspect the Pages deployment in the repository’s **Actions** tab and confirm that the publishing source is `main` / `/(root)` and that `index.html` is at that source’s top level.

GitHub Pages publishing settings and deployment are separate from creating a repository. A repository existing or having Pages enabled does not itself mean a site artifact has been deployed.

## Features and honest limitations

- **Network discovery:** capability check only. Standard browsers do not expose nearby SSIDs, Wi-Fi encryption/security protocols, or signal strength, so this page does not invent scan results. Use the operating system or an authorized native diagnostic application for actual device discovery.
- **Wi-Fi security auditor:** a local, self-reported router-security checklist with recommendations; it is not a radio or router scan.
- **Password recovery:** safe recovery guidance. Browsers cannot read OS keychains or reveal saved Wi-Fi credentials. The app does not extract credentials or claim a recovery succeeded.
- **Password tester:** analyzes a sample in browser memory and offers heuristic feedback. Never enter a current, reused, or sensitive password. No password is logged, saved, or sent.
- **Educational lab:** a tiny, fixed dictionary demonstration against only the sample entered in the page. It makes no network connections and is not a real password-cracking benchmark.
- **Reports:** downloads a JSON report containing the actual self-assessment selections and clear unavailable statuses—not fabricated network observations.
- **Terminal and settings:** show page actions and explain privacy behavior.

## Privacy and security

This application is educational and defensive. It does not scan or connect to networks, access saved credentials, attack routers, or send data to a service. Do not use the toy lab to judge a real credential. Browser extensions and hosting-platform behavior are outside the application’s control.

## Testing

1. Open `index.html` and verify all modules render at desktop and mobile widths.
2. In Network Discovery, click **CHECK BROWSER CAPABILITIES**. It should report browser limitations and show no fabricated network list.
3. Change the checklist and click **ASSESS MY CHECKLIST**; the count and advice should update.
4. Enter a throwaway password sample in Password Strength Tester and analyze; verify the score/checks change. Click **CLEAR** and confirm the field and score clear.
5. In Educational Lab, try `password` and `a-unique-toy-sample`; observe the local progress and different outcomes. Reset the lab.
6. Download a session report and inspect its JSON. It should state that no network scan or credential recovery occurred.
7. Clear notes and terminal log, and check the privacy statement.
8. For static-site validation, run `python -m http.server 8000` and visit `http://localhost:8000`.

No Python backend is included because a static GitHub Pages site cannot securely or portably perform privileged OS Wi-Fi operations. Native integrations would require a separately installed, permission-aware backend and are intentionally not pretended here.
