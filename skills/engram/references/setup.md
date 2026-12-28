# Connect to Engram

Give these steps to the user when the Engram tools are not connected. The user
does each step. Never ask the user to paste a token into the chat.

## 1. Get an account

1. Open https://engram.arjunkhera.io/account/signup and make an account.
2. A new account waits for approval by the Engram operator. The page at
   `/account/pending` shows this. Wait for the approval.

## 2a. Connect claude.ai (web, desktop and phone)

1. In claude.ai, open **Settings → Connectors**. Select **Add**, then
   **Add custom connector**.
2. Name: `Engram`. URL: `https://engram.arjunkhera.io/mcp`.
3. Select **Add**, then **Connect**. Sign in to Engram and select
   **Allow access**.
4. In a chat, select **+**, then **Connectors**, and turn on Engram.

The connector acts as the user (a user principal). It works on the phone too,
after you add it on the web once. A free Claude plan can hold one custom
connector. On a Team or Enterprise plan, an owner adds the connector first.

## 2b. Connect Claude Code

**Sign in** (you need no token):

```sh
claude mcp add --transport http --scope user engram https://engram.arjunkhera.io/mcp
claude mcp login engram
```

The second command opens a browser. Sign in to Engram and select
**Allow access**. An older Claude Code has no `login` command: run `/mcp`
in Claude Code, pick `engram`, and sign in there.

**Use a token** (when the sign-in does not work):

1. Open https://engram.arjunkhera.io/account/dashboard and make a token.
   The dashboard shows it once. Copy it.
2. Put it in your shell profile, not in a file in a repo:
   `export ENGRAM_TOKEN=<the token>`
3. Add the server:

   ```sh
   claude mcp add --transport http --scope user engram \
     https://engram.arjunkhera.io/mcp \
     --header "Authorization: Bearer $ENGRAM_TOKEN"
   ```

4. Run `claude mcp list` and check that `engram` shows as connected.

A dashboard token is a user principal. It expires; make a new one on the
dashboard when calls fail with 401. This command saves the token itself, so
after a new token, run `claude mcp remove engram --scope user` and add the
server again.

## 2c. Connect Cursor

**Sign in** (you need no token):

1. Add this to `~/.cursor/mcp.json`:

   ```json
   {
     "mcpServers": {
       "engram": { "url": "https://engram.arjunkhera.io/mcp" }
     }
   }
   ```

2. In Cursor, open the MCP part of the settings and select **Connect** beside
   `engram`. Sign in to Engram and select **Allow access**.

Cursor signs in through `http://localhost:8787/callback`. If another program
uses port 8787, stop it during the sign-in.

**Use a token** (when the sign-in does not work): make one on
https://engram.arjunkhera.io/account/dashboard and keep it in `ENGRAM_TOKEN` in
your shell profile. Then use this entry:

```json
{
  "mcpServers": {
    "engram": {
      "url": "https://engram.arjunkhera.io/mcp",
      "headers": { "Authorization": "Bearer ${env:ENGRAM_TOKEN}" }
    }
  }
}
```

## 2d. Connect VS Code

**Sign in** (you need no token):

1. Add the server:

   ```sh
   code --add-mcp '{"name":"engram","type":"http","url":"https://engram.arjunkhera.io/mcp"}'
   ```

2. In VS Code, run **MCP: List Servers** from the Command Palette, pick
   `engram`, and start it. Allow the sign-in, sign in to Engram, and select
   **Allow access**.

**Use a token** (when the sign-in does not work): make one on
https://engram.arjunkhera.io/account/dashboard. Then run **MCP: Open User Configuration** and use this. VS Code
asks for the token once and keeps it.

```json
{
  "inputs": [
    { "id": "engram-token", "type": "promptString", "description": "Engram token", "password": true }
  ],
  "servers": {
    "engram": {
      "type": "http",
      "url": "https://engram.arjunkhera.io/mcp",
      "headers": { "Authorization": "Bearer ${input:engram-token}" }
    }
  }
}
```

## 2e. Connect the Codex CLI

**Sign in** (you need no token):

```sh
codex mcp add engram --url https://engram.arjunkhera.io/mcp
codex mcp login engram
```

The sign-in opens a browser. Sign in to Engram and select **Allow access**.
If the first command already signed you in, skip the second.

**Use a token** (when the sign-in does not work): make one on
https://engram.arjunkhera.io/account/dashboard and keep it in `ENGRAM_TOKEN` in
your shell profile. Then run:

```sh
codex mcp add engram --url https://engram.arjunkhera.io/mcp --bearer-token-env-var ENGRAM_TOKEN
```

## 3. Add this skill

- **claude.ai:** download `engram-skill.zip` from
  https://github.com/Arjunkhera/engram-claude-plugin/releases/latest/download/engram-skill.zip.
  Then open Settings → Capabilities → Skills, and upload it. Code execution
  must be on.
- **Claude Code:** run these two commands in Claude Code:

  ```text
  /plugin marketplace add Arjunkhera/engram-claude-plugin
  /plugin install engram@engram
  ```

## 4. Check

Ask: "What types does my Engram have?" The agent calls `types_list` and lists
`note`, `task`, `journal`, `project`, `person` and others.
