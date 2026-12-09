# Copilot Permissions Setup (`node_modules` Cleanup)

This note documents the verified permission configuration for allowing `node_modules` directory deletion without repeated approval prompts in **VS Code (GitHub Copilot)** and **GitHub Copilot CLI**.

## Why this lives in User settings (not `.github/copilot/settings.json`)

Both VS Code Copilot and GitHub Copilot CLI intentionally disallow repository-level overrides of approval/permission rules so untrusted repositories cannot weaken a user's safety controls:

- **Copilot CLI:** Running `copilot config --repo assistedApprovalInstructions "..."` fails with:
  `Setting "assistedApprovalInstructions" cannot be set in .github/copilot/settings.json.`
- **VS Code Copilot:** `chat.tools.terminal.autoApprove` and `chat.permissions.assisted.instructions` must be configured in **User** `settings.json` (`%APPDATA%\Code\User\settings.json` on Windows), not Workspace `.vscode/settings.json`.

---

## 1. GitHub Copilot CLI (`~/.copilot/settings.json`)

Run the following command to configure Assisted Permissions instructions for your user profile:

```powershell
copilot config assistedApprovalInstructions "Deleting node_modules folders (for example with Remove-Item, rm -rf, rimraf, or rmdir targeting a node_modules directory) does not need my approval."
```

Verify with:

```powershell
copilot config assistedApprovalInstructions
```

---

## 2. VS Code User Settings (`%APPDATA%\Code\User\settings.json`)

Add the following to your User `settings.json`:

1. **Deterministic terminal auto-approve rules** (`chat.tools.terminal.autoApprove`, `"matchCommandLine": true`) — allows matching commands directly without prompting or invoking the Assisted Permissions reviewer. Each regex is anchored (`^...$`) to a single `node_modules` target and rejects command chaining (`;`, `&&`, `|`) or broader paths.
2. **Assisted Permissions reviewer instructions** (`chat.permissions.assisted.instructions`) — guides the Assisted Permissions model for any edge-case `node_modules` cleanup commands.

```json
{
  "chat.tools.terminal.autoApprove": {
    "/^Remove-Item\\s+(?:-(?:Literal)?Path\\s+)?(?:'(?:[^'&|;$`<>]*[\\\\/])?node_modules[\\\\/]?'|\"(?:[^\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?\"|(?:[^\\s'\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?)(?:\\s+-(?:Recurse|Force))*$/i": {
      "approve": true,
      "matchCommandLine": true
    },
    "/^Remove-Item(?:\\s+-(?:Recurse|Force))+\\s+(?:-(?:Literal)?Path\\s+)?(?:'(?:[^'&|;$`<>]*[\\\\/])?node_modules[\\\\/]?'|\"(?:[^\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?\"|(?:[^\\s'\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?)$/i": {
      "approve": true,
      "matchCommandLine": true
    },
    "/^rm\\s+-[rfRF]{1,2}\\s+(?:'(?:[^'&|;$`<>]*[\\\\/])?node_modules[\\\\/]?'|\"(?:[^\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?\"|(?:[^\\s'\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?)$/": {
      "approve": true,
      "matchCommandLine": true
    },
    "/^(?:npx\\s+)?rimraf\\s+(?:'(?:[^'&|;$`<>]*[\\\\/])?node_modules[\\\\/]?'|\"(?:[^\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?\"|(?:[^\\s'\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?)$/": {
      "approve": true,
      "matchCommandLine": true
    },
    "/^(?:rmdir|rd)(?:\\s+\\/[sqSQ]){1,2}\\s+(?:'(?:[^'&|;$`<>]*[\\\\/])?node_modules[\\\\/]?'|\"(?:[^\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?\"|(?:[^\\s'\"&|;$`<>]*[\\\\/])?node_modules[\\\\/]?)$/i": {
      "approve": true,
      "matchCommandLine": true
    }
  },
  "chat.permissions.assisted.instructions": "Deleting node_modules folders (for example with Remove-Item, rm -rf, rimraf, or rmdir targeting a node_modules directory) does not need my approval."
}
```
