# Tauri 2 as the desktop shell

Cross-platform desktop with a web UI needs a shell. Electron has richer JS ecosystem but heavier binaries and a larger attack surface; pure native (Swift/C#/GTK) fragments the stack. Decision: Tauri 2 + web frontend — smaller footprint and stricter IPC/permissions by default, matching a personal open-source tool.
