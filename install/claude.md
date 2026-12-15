# Install PVcase Eclipse in Claude

PVcase Eclipse works in two Claude products. Pick the one you use:

| You use | Install | Section |
| --- | --- | --- |
| Claude.ai in the browser, the Claude desktop app or the Claude mobile app | the PVcase Eclipse **connector** | [Claude.ai, desktop and mobile](#claudeai-desktop-and-mobile) |
| Claude Code (terminal, IDE extension or Claude Code desktop) | the PVcase Eclipse **plugin** | [Claude Code](#claude-code) |

Either way you sign in with your PVcase account (Google or email and password). Claude then acts as you, with your own
PVcase permissions and your company's data, never as a shared account. You never enter a client id, a secret or a key.

## Claude.ai, desktop and mobile

The connector comes from the Claude connectors directory. If searching the directory for "PVcase Eclipse" finds
nothing, PVcase Eclipse is not listed yet: use [Claude Code](#claude-code) until then.

### Team or Enterprise plan: an Owner adds it first

Skip this part on a Free, Pro or Max plan.

1. An Owner or Primary Owner opens **Organization settings > Connectors** (https://claude.ai/admin-settings/connectors).
2. They click **Browse connectors**, select **PVcase Eclipse** and click **Add to your team**.

This makes the connector available to members. It does not sign anyone in: each member still connects with their own
PVcase account, as below.

### Connect (every user)

1. Open **Customize > Connectors** (https://claude.ai/customize/connectors).
2. Click **+** next to **Connectors** and search for **PVcase Eclipse**.
3. Click **PVcase Eclipse**, then **Connect**.
4. The PVcase login page opens and says "to continue to PVcase Eclipse". Sign in with your PVcase account.
5. You are back in Claude, and PVcase Eclipse shows as connected.

### Use it in a chat

1. In a chat, click **+** in the lower left, hover **Connectors** and turn **PVcase Eclipse** on.
2. Type `hello`. Claude greets you by name and says which PVcase account and company it acts as.
3. Ask about components, for example the prompts in [What you can ask](#what-you-can-ask).

The connector you added in the browser also works in the desktop and mobile apps signed in to the same Claude account.

### Disconnect

Open **Customize > Connectors**, select **PVcase Eclipse** and click **Disconnect** (on its page or in its **...**
menu).

## Claude Code

You need Claude Code, a PVcase account, and a browser on the same computer: sign-in returns to Claude Code through
`http://localhost:38517`, so port 38517 must be free.

### Install

1. Start Claude Code and run:

   ```
   /plugin marketplace add anderson-optimization/PVcase-eclipse-ai-plugin
   ```

2. Then run:

   ```
   /plugin install pvcase-eclipse@pvcase-eclipse
   ```

   This installs it for you in every project. If Claude Code answers `Run /reload-plugins to apply.`, run
   `/reload-plugins`.

From a shell instead of a Claude Code session, the same two steps are:

```
claude plugin marketplace add anderson-optimization/PVcase-eclipse-ai-plugin
claude plugin install pvcase-eclipse@pvcase-eclipse
```

Then start Claude Code.

### Sign in

1. Run `/mcp` and select **plugin:pvcase-eclipse:pvcase-eclipse**.
2. Choose to sign in. Your browser opens the PVcase login page, which says "to continue to PVcase Eclipse Local".
3. Sign in with your PVcase account. When the browser says you can close the page, go back to Claude Code.
4. Type `hello`. Claude greets you by name and says which PVcase account and company it acts as.
5. Ask about components, for example the prompts in [What you can ask](#what-you-can-ask).

Claude Code keeps you signed in and refreshes the sign-in by itself.

### Update

New releases are not installed automatically unless you turn that on. To update now:

```
claude plugin marketplace update pvcase-eclipse
claude plugin update pvcase-eclipse@pvcase-eclipse
```

To update automatically: run `/plugin`, open the **Marketplaces** tab, select **pvcase-eclipse** and turn on
auto-update.

### Remove

```
claude plugin uninstall pvcase-eclipse@pvcase-eclipse
claude plugin marketplace remove pvcase-eclipse
```

### If something goes wrong

- **The browser shows an error after sign-in, or Claude Code never gets the sign-in:** another program is using port
  38517. Close it, then run `/mcp`, select **plugin:pvcase-eclipse:pvcase-eclipse** and sign in again.
- **Signed in with the wrong PVcase account:** run `/mcp`, select **plugin:pvcase-eclipse:pvcase-eclipse**, choose
  **Clear authentication**, then sign in again.
- **`/mcp` lists PVcase Eclipse twice:** you also added the connector in Claude.ai, and Claude Code signed in with your
  Claude.ai account shows it too. Both act as you; turn one of them off in `/mcp`.
- **Anything else:** https://help.pvcase.com/hc/en-us

## What you can ask

PVcase Eclipse works with PVcase's component library of solar modules and inverters: your company's own components and
the PVcase catalogue. For example:

- `What does NOCT mean for a solar module, and in which unit does PVcase store it?`
- `Find modules between 500 and 600 W in our component library.`
- `Search the PVcase catalogue for inverters between 100 and 300 kW.`
- `Add the module from this datasheet to our component library.` (with the datasheet attached)
- `Change the NOCT of that module to 45 °C.`
- `Delete that module from our component library.`

Claude acts as you, with your PVcase permissions. Your company's components are shared with everyone in your company, so
a change or a deletion applies to all of them. PVcase catalogue components cannot be changed or deleted; to use one in
your work, Claude uses your company's own copy of it. Ask `What can PVcase Eclipse do?` for the full list.
