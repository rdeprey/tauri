---
"tauri": minor:feat
"tauri-runtime": minor:feat
---

Add `RuntimeHandle::custom_protocol_ipc`, which tells Tauri whether the runtime's webviews can read custom protocol request bodies. The IPC script now asks the runtime instead of checking for Android, so a runtime whose Android webview reads request bodies sends commands, and their raw binary arguments, through the `ipc` custom protocol. The default keeps today's behavior: `false` on Android, `true` elsewhere.
