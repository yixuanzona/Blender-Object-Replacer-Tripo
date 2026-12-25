# First run

[Back to README](README.md) · [繁體中文](skills/blender-object-replacer-tripo/START-HERE.md)

MCP lets Codex connect to other tools. Tripo builds models in the cloud. Blender edits the scene on your computer. Use your own accounts and start with an image you can share.

### 1. Load the skill

Install the [Codex CLI](https://developers.openai.com/codex/cli/). Use PowerShell on Windows or Terminal on macOS for the commands below. Run `codex --version` to check the installation.

Copy the folder described in the README. On Windows, press Win + R and open `%USERPROFILE%`. On macOS, use Finder → Go → Go to Folder and enter `~`. Create `.agents` and then `skills` inside it if needed. Check that [Codex can find](https://learn.chatgpt.com/docs/build-skills) `~/.agents/skills/blender-object-replacer-tripo/SKILL.md`.

Open a terminal in your project folder, run `codex` and sign in. Ask “Start $blender-object-replacer-tripo in English. Just show the menu.” Expect six modes. Restart Codex if the skill is missing.

### 2. Connect only what you need

Use a separate terminal. Run `codex mcp list` and skip existing connections. Cutouts require an image editor with masking and fill capabilities. You can also supply your own prepared images.

**Tripo for model generation** · [Provider instructions](https://github.com/Tripo-Developer/Tripo-Studio-MCP/blob/main/INSTALL.md)

```sh
codex mcp add tripo --url https://msapi.tripo3d.ai/mcp
```

Approve access in your browser. If the browser doesn’t open, run `codex mcp login tripo`. Never paste credentials into chat.

**Blender for scene editing** · This example uses the third-party [MCP for Blender](https://github.com/ahujasid/mcp-for-blender). Review it first because it can run local code. Keep it local.

Install [Blender](https://www.blender.org/download/) and [uv](https://docs.astral.sh/uv/getting-started/installation/). Open Blender once, save your work and quit. Check `uvx --version`, then run each line.

```sh
uvx mcp-for-blender install-addon
codex mcp add blender --env DISABLE_TELEMETRY=true -- uvx mcp-for-blender
```

Reopen Blender. Press N over the 3D viewport. Under **MCP for Blender**, click **Start MCP Server** if needed. Leave the target scene open.

### 3. Check before spending credits

Start a fresh Codex chat and ask “Use $blender-object-replacer-tripo in English. Check connections only. Don’t upload, generate, export or change my scene.”

Check the scene name and objects. If the wrong scene appears, stop the add-on in the other window and start it in the correct one. Check credits in [Tripo Studio](https://studio.tripo3d.ai/) if unavailable through MCP.

Try one object first. Save Blender edits when satisfied. To resume, reopen the same project and ask “Use $blender-object-replacer-tripo to check progress before continuing. Don’t resubmit jobs.” Local progress records cannot restore unsaved Blender edits.
