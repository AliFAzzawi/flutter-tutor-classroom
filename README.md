# flutter-tutor-classroom

A ready-to-use classroom for **Flutter Tutor**, the VS Code teacher that types Flutter code and speaks the reason for every line. Students use it in the browser with GitHub Codespaces. They install nothing.

```
flutter-tutor-classroom/
├── .devcontainer/
│   ├── devcontainer.json            # sets up Flutter, Claude CLI and the extension
│   └── flutter-tutor-0.9.2.vsix     # the Flutter Tutor extension
├── projects/                        # apps the tutor creates are saved here
└── README.md
```

## For students
1. Click **Code → Codespaces → Create codespace on main**.
2. Wait for the first build (several minutes).
3. Click the **Flutter Tutor** icon in the left bar and start a lesson.

Sound plays in your browser. Click once on the page if the browser blocks audio.

## For the teacher
- Share this repo with students, or put it in a GitHub Classroom or organization so the organization pays for Codespaces.
- Optional: run `Flutter Tutor: Set ElevenLabs API Key` for natural voices. Without a key the tutor uses the system voice or saved audio.
- Optional: run `claude` in the terminal and log in to let students generate new lessons. The 13 bundled lessons work without it.

## Notes
- The extension is installed by `postCreateCommand`. If it is missing, open the Extensions view, choose **... → Install from VSIX**, and select `.devcontainer/flutter-tutor-0.9.2.vsix`.
- This setup has not been tested in a real Codespace yet.
