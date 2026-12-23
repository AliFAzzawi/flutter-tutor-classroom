# CodeVoice Tutor classroom (flutter-tutor-classroom)

A ready-to-use classroom for **CodeVoice Tutor**, the VS Code teacher that types Flutter, Python and C++ code and speaks the reason for every line. Students use it in the browser with GitHub Codespaces. They install nothing.

```
flutter-tutor-classroom/
├── .devcontainer/
│   ├── devcontainer.json            # sets up Flutter, Claude CLI and the extension
│   └── codevoice-tutor-2.1.0.vsix     # the CodeVoice Tutor extension
├── projects/                        # apps the tutor creates are saved here
└── README.md
```

## For students
1. Click **Code → Codespaces → Create codespace on main**.
2. Wait for the first build (several minutes).
3. Click the **CodeVoice Tutor** icon in the left bar and start a lesson.

Sound plays in your browser. Click once on the page if the browser blocks audio.

## For the teacher
- Share this repo with students, or put it in a GitHub Classroom or organization so the organization pays for Codespaces.
- Optional: run `CodeVoice Tutor: Set ElevenLabs API Key` for natural voices. Without a key the tutor uses the system voice or saved audio.
- Optional: run `claude` in the terminal and log in to let students generate new lessons. The 13 bundled lessons work without it.

## Notes
- The extension is installed by `postCreateCommand`. If it is missing, open the Extensions view, choose **... → Install from VSIX**, and select `.devcontainer/codevoice-tutor-2.1.0.vsix`.
- This setup has not been tested in a real Codespace yet.

## What the Codespace installs
`.devcontainer/devcontainer.json` uses the Flutter image, then installs `build-essential` (g++ for C++), Python 3 with `venv` and `pip`, turns on Flutter web, tries to install the CodeVoice Tutor extension from `.devcontainer/codevoice-tutor-2.1.0.vsix`, and sets the tutor to play sound in the browser (`audioOutput: panel`). If the tutor icon is missing, install the `.vsix` by hand (Extensions, then `...`, then Install from VSIX). Not tested in a real Codespace.

## C# (Avalonia) in the Codespace
The devcontainer adds the .NET 8 SDK, the C# extension and the `desktop-lite` virtual desktop (port 6080, password `vscode`). When a C# lesson runs `dotnet run`, the Avalonia window appears on that desktop and the tutor opens it in your browser. Not tested in a real Codespace yet.
