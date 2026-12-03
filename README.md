# Smart Attendance System

A Flask-based Smart Attendance web application using OpenCV LBPH face recognition. The application includes role-based admin/teacher access, student and teacher management, camera-based face enrollment, live attendance, manual attendance, Excel reports, and audit logs.

## Features

- Admin and teacher login with hashed passwords and role-based permissions.
- Admin can create and delete teacher accounts.
- Add, edit, search, and delete student records.
- Capture face samples through a browser camera; photo upload is also available as a fallback.
- Train and retrain an OpenCV LBPH face-recognition model.
- Live browser-camera attendance with duplicate prevention for each date and subject.
- Manual attendance with Present, Absent, and Late statuses.
- Attendance filtering and downloadable Excel reports.
- Admin audit log.

## Project structure

```text
Smart-Attendance-System-Updated/
├── app.py
├── requirements.txt
├── Procfile
├── render.yaml
├── .env.example
├── .gitignore
├── README.md
├── models/
│   └── haarcascade_default.xml
├── data/
│   ├── faces/              # Captured student face samples (not committed)
│   └── models/             # Trained LBPH model (not committed)
├── exports/                # Generated reports (not committed)
├── static/
│   ├── app.js
│   ├── camera.js
│   ├── enrollment.js
│   └── style.css
└── templates/
    ├── base.html
    ├── login.html
    ├── dashboard.html
    ├── students.html
    ├── teachers.html
    ├── faces.html
    ├── live.html
    ├── attendance.html
    ├── audit.html
    └── error.html
```

## Run locally on macOS

Use Python 3.10 or 3.11 for the best compatibility with the OpenCV packages.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Open <http://127.0.0.1:5000> in your browser. The default local admin username and password are configured in `.env.example`. Change the password and secret key before using the application beyond local testing.

The browser camera requires permission and a secure context: use `localhost` locally or HTTPS after deployment.

## First-time application setup

1. Sign in as the administrator.
2. Add student records under **Students**.
3. Open **Face Samples** and capture several clear samples for each student, with one face visible per frame.
4. Train/retrain the face-recognition model.
5. Open **Live Attendance**, allow camera access, and enter the subject.
6. Review records under **Attendance** and export an Excel report when needed.
7. Create teacher accounts under **Teachers**.

## GitHub

GitHub stores the source code; it does not run the Flask/Python application. This repository excludes the virtual environment, local database, captured face photographs, trained face model, generated exports, and local secrets.

```bash
git add .
git commit -m "Organize Smart Attendance project"
git push origin main
```

## Deploy to Render

1. Push the project to GitHub.
2. In Render, create a Blueprint using this repository; Render will read `render.yaml`.
3. Set the `ADMIN_PASSWORD` environment variable to a strong password when prompted.
4. Deploy and open the HTTPS URL.
5. Keep the persistent disk mounted at `/opt/render/project/src/data`. The SQLite database, face samples, and trained model are stored in this directory.

The included Render configuration is a starter deployment setup. Review build logs and verify package compatibility if the host changes its Python runtime. For larger deployments or multiple application instances, consider PostgreSQL and shared persistent storage.

## Privacy and limitations

- Face recognition is probabilistic. LBPH confidence is not a calibrated identity probability; test under your actual camera and lighting conditions.
- The live browser stream sends individual camera frames to the server for processing; it does not record video.
- Obtain informed consent before collecting biometric data. Restrict access, define a retention/deletion policy, and follow applicable institutional and local privacy requirements.
- This is an educational project, not a certified attendance or biometric security system.

## Troubleshooting

- **`cv2.face` missing:** install the `opencv-contrib-python-headless` package and remove conflicting OpenCV packages from the same environment.
- **No face detected:** use a well-lit, front-facing image with one visible face.
- **Camera unavailable:** allow camera permission and use localhost or HTTPS rather than an insecure remote HTTP URL.
- **Unknown faces:** capture more varied samples and retrain the model. A lower LBPH distance threshold is stricter.


- You can directly Access Website Available at primary URL https://smart-attendance-system-final.onrender.com
