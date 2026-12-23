# Code Tutor classroom (flutter-tutor-classroom)

A ready-to-use classroom for **Code Tutor**, the VS Code teacher that types Flutter, Python and C++ code and speaks the reason for every line. Students use it in the browser with GitHub Codespaces. They install nothing.

```
flutter-tutor-classroom/
├── .devcontainer/
│   ├── devcontainer.json            # sets up Flutter, Claude CLI and the extension
│   └── code-tutor-1.0.0.vsix     # the Code Tutor extension
├── projects/                        # apps the tutor creates are saved here
└── README.md
```

## For students
1. Click **Code → Codespaces → Create codespace on main**.
2. Wait for the first build (several minutes).
3. Click the **Code Tutor** icon in the left bar and start a lesson.

Sound plays in your browser. Click once on the page if the browser blocks audio.

## For the teacher
- Share this repo with students, or put it in a GitHub Classroom or organization so the organization pays for Codespaces.
- Optional: run `Code Tutor: Set ElevenLabs API Key` for natural voices. Without a key the tutor uses the system voice or saved audio.
- Optional: run `claude` in the terminal and log in to let students generate new lessons. The 13 bundled lessons work without it.

## Notes
- The extension is installed by `postCreateCommand`. If it is missing, open the Extensions view, choose **... → Install from VSIX**, and select `.devcontainer/code-tutor-1.0.0.vsix`.
- This setup has not been tested in a real Codespace yet.
