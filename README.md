# OXE-extension-floor-plan-O2G-API-sample
Alcatel-Lucent OmniPCX Enterprise O2G API sample for extension floor plan development
Guide for deploy OXE-StatusBoard-Synology.zip (fresh, full-stack source) for docker in Synology NAS
________________________________________
Step 0 — Check your NAS supports it
Container Manager requires a 64-bit Intel/AMD (x86_64) Synology running DSM 7.2+ (e.g. DS224+, DS723+, DS923+, DS1621+, most "+" models). Entry ARM models (DS223j, DS120j, etc.) can't run it — in that case we'd fall back to Option 2 from before.

Step 1 — Install Container Manager
1.	Open Package Center → search Container Manager → Install.
2.	This creates a docker shared folder automatically (/volume1/docker).

Step 2 — Create folders and upload the source
In File Station:
1.	Create the data folder: /volume1/docker/oxe-status-board (this will hold layout.json — your floor plans and markers).
2.	Create the source folder: /volume1/docker/oxe-status-board-src.
3.	Upload OXE-StatusBoard-Synology.zip into that source folder.
4.	Right-click the zip → Extract → Extract Here, then move the contents of the extracted app/ folder up so the source folder directly contains Dockerfile, docker-compose.yml, package.json, src/, api/, etc. Delete the zip and empty app/ shell afterward.

Step 3 — Set your passwords before building
In File Station, open docker-compose.yml with Text Editor (install from Package Center if needed) and change:
yaml
ADMIN_PASSWORD: ${ADMIN_PASSWORD:-admin}         ← replace 'admin' with your password
ADMIN_SECRET: ${ADMIN_SECRET:-change-me...}      ← replace with a long random string
(Alternatively leave it and use a .env file — but editing directly is simplest for a one-off.)

Step 4 — Create the project
1.	Open Container Manager → left menu Project → Create.
2.	Project name: oxe-status-board
3.	Path: select /docker/oxe-status-board-src
4.	Source: choose "Create docker-compose.yml" → it will detect and show the existing docker-compose.yml content in the editor . Verify your edited values are there → Next.
5.	Web portal settings: when asked, leave the port mapping as defined (3000) → Next → Done.
Container Manager now builds the image from the Dockerfile and starts the container. First build takes 5–15 minutes on a NAS CPU (npm install + frontend build). Watch progress under Project → oxe-status-board, or Container → oxe-status-board → Log — done when you see Server running on http://localhost:3000/.
If the build fails with out-of-memory errors on a 1–2 GB RAM model, tell me — the fallback is building the image on a PC (docker build + docker save), then importing the .tar via Container Manager → Image → Add.

Step 5 — Use it
•	Status board: http://<nas-ip>:3000/
•	Admin portal: http://<nas-ip>:3000/admin → sign in with your ADMIN_PASSWORD
•	Upload a floor plan, place markers, Publish — the layout lands in /volume1/docker/oxe-status-board/layout.json (visible in File Station, backup-able with Hyper Backup).

Step 6 — Daily operations
Task 	Where 
Stop/start	Container Manager → Project → select → Stop / Start
View logs	Container → oxe-status-board → Log
Update the app	Replace changed files in the source folder → Project → Action → Build (data in the volume is untouched) 
Change password	Edit env in the compose (Project → stop → edit → build), restart
Auto-start on NAS boot	Already handled — restart: unless-stopped
Optional — nice URL + HTTPS
Control Panel → Login Portal → Advanced → Reverse proxy → Create:
•	Source: HTTPS, hostname pbxboard.your-domain.com, port 443 (assign your certificate)
•	Destination: HTTP, localhost, port 3000
Then users open https://pbxboard.your-domain.com instead of the raw IP:port — recommended once you go live.

