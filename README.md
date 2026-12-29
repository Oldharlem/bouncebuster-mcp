<img src="https://www.bouncebuster.app/icon.svg" width="72" height="72" alt="BounceBuster logo">

# BounceBuster: local email verification MCP server

Clean and verify an email list from your AI assistant, without pasting it into the chat. Claude, Codex, Cursor or another MCP client gives it the path of a CSV or Excel file. It checks the addresses in the email column on your own computer, writes a clean copy next to the original, and answers with counts. **It never passes the addresses in the list to the model or to a validation vendor.**

- Checks format, domain, MX records and the mailbox (SMTP, straight to the recipient's own mail server, no email sent)
- Reads `.csv`, `.xlsx` and `.xls`. The original file is never changed
- Free for 600 addresses a month, no account or API key. A list has to fit in what is left of the month, or nothing is checked. Unlimited is [$19 once](https://www.bouncebuster.app/buy/github)
- macOS 11+ (Apple Silicon and Intel) and Windows 10+, signed. No Linux build
- Registry name: `app.bouncebuster/email-verification`

Prefer a window over a chat? The [BounceBuster desktop app](https://www.bouncebuster.app/downloads) also checks format, domain, MX and mailbox, and shares the license.

Documentation: <https://www.bouncebuster.app/mcp>

> **Not the npm package `bouncebuster`.** That one belongs to bouncebuster.io, needs an API key and sends the addresses to that company's cloud. bouncebuster.io and bouncebuster.ai are other companies with the same name. This program is called `bouncebuster-mcp` and comes from the releases here, not from npm.

## Install

### Claude Desktop

Download [`bouncebuster-mcp.mcpb`](https://github.com/Oldharlem/bouncebuster-mcp/releases/latest/download/bouncebuster-mcp.mcpb) and open it.

### Other clients

Get the program first.

macOS:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://github.com/Oldharlem/bouncebuster-mcp/releases/latest/download/bouncebuster-mcp-macos.tar.gz | tar xz -C ~/.local/bin
```

Windows (PowerShell). The last line prints the path to use below:

```powershell
$dir = "$env:LOCALAPPDATA\BounceBuster"
Invoke-WebRequest https://github.com/Oldharlem/bouncebuster-mcp/releases/latest/download/bouncebuster-mcp-windows.zip -OutFile "$env:TEMP\bouncebuster-mcp.zip"
Expand-Archive "$env:TEMP\bouncebuster-mcp.zip" $dir -Force
"$dir\bouncebuster-mcp.exe"
```

Then register it.

**Claude Code**

```sh
claude mcp add --scope user bouncebuster -- ~/.local/bin/bouncebuster-mcp
```

**Codex**

```sh
codex mcp add bouncebuster -- ~/.local/bin/bouncebuster-mcp
```

**ChatGPT desktop app**

It shares its MCP settings with Codex, so the command above covers both. Without Codex: Settings, MCP servers, Add server, STDIO, and the path of the program as the command. This follows OpenAI's documentation. We haven't tested it ourselves.

**Cursor, now Grok Build** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "bouncebuster": { "type": "stdio", "command": "/Users/you/.local/bin/bouncebuster-mcp" }
  }
}
```

**VS Code with Copilot** (`~/.copilot/mcp-config.json`)

```json
{
  "mcpServers": {
    "bouncebuster": {
      "type": "stdio",
      "command": "/Users/you/.local/bin/bouncebuster-mcp",
      "tools": ["*"]
    }
  }
}
```

On Windows, use the path the installer printed. In the two JSON files, write every backslash twice.

Tested in Claude Desktop and Claude Code on macOS. The other setups, and Windows, follow the vendors' documentation.

Any client that can start a stdio server works. The command takes no arguments.

## Use

> Clean ~/Desktop/newsletter.csv with BounceBuster and tell me what you removed.

You get `newsletter-cleaned.csv` without the invalid rows and `newsletter-removed.csv`, which lists every invalid address with the reason. This is all the model gets, from a real run on a six-row test file with the folder and file name changed:

```json
{
  "job_id": "job-1",
  "status": "done",
  "checked": 6,
  "total": 6,
  "report": {
    "cleaned_file": "/Users/you/Desktop/newsletter-cleaned.csv",
    "removed_file": "/Users/you/Desktop/newsletter-removed.csv",
    "email_column": { "number": 2, "name": "email", "email_confidence": 83 },
    "first_row": "header",
    "rows_kept": 3,
    "rows_removed": 3,
    "rows_without_address": 0,
    "addresses_checked": 6,
    "valid": 3,
    "invalid": 3,
    "invalid_by_reason": {
      "Hard bounce - Domain doesn't exist": 1,
      "Hard bounce - Invalid format": 1,
      "Hard bounce - Mailbox doesn't exist": 1
    },
    "mailbox_check": { "status": "ran", "confirmed": 2, "catch_all": 0, "unclear": 1 },
    "dns_unchecked": 0
  }
}
```

Unclear means the mail server gave no straight answer. Those rows are kept.

More to ask:

> How many unique addresses are in ~/Documents/customers.xlsx, and do they fit the free tier?

> Check whether info@example.com and sales@example.com still exist.

| Tool | What it does |
| --- | --- |
| `clean_list` | Checks each unique address in the email column and writes the cleaned copy |
| `inspect_list` | Rows, columns and number of unique addresses. Checks nothing |
| `get_clean_status` | Follows a long list until it is done |
| `check_emails` | Checks up to 50 addresses typed in the chat, and says per address whether the mailbox is confirmed |
| `license_status` | Checks left this month |
| `proxy_status` | Tests the optional proxy, or explains how to set one up |
| `activate_license` | Turns on unlimited checks with a license key |

## Port 25 blocked? Use a proxy

Skip this if `mailbox_check` says `ran`. Many home networks, and some offices, block outgoing port 25, which the mailbox check needs. The result then says `blocked` and you get the format and DNS checks only. Try another network first. If that doesn't help, the mailbox check can go through a SOCKS5 proxy that allows port 25. This is optional and off by default.

1. Get such a proxy. [Proxy25](https://proxy25.com/) sells them for this purpose. We have no ties to them, and any other SOCKS5 proxy that allows port 25 should work too. Ask for the host, port, username and password, and which HELO name and sender address to use.
2. Give the details to BounceBuster, not to the assistant:
   - **Claude Desktop:** Settings, Extensions, BounceBuster. Fill in the proxy as `socks5://user:password@host:port`, and the HELO name and sender address below it.
   - **Other clients:** set `BOUNCEBUSTER_PROXY` to that address, and `BOUNCEBUSTER_PROXY_HELO` and `BOUNCEBUSTER_PROXY_FROM` to the HELO name and sender address, as environment variables of the server.
   - **With the desktop app:** version 2.5.0 and later have the same fields in Settings, and this server uses them too.
3. Restart the client and ask: *Does my BounceBuster proxy work?*

In Claude Code, for example:

```sh
claude mcp remove --scope user bouncebuster
claude mcp add --scope user bouncebuster \
  -e BOUNCEBUSTER_PROXY='socks5://user:password@host:port' \
  -e BOUNCEBUSTER_PROXY_HELO=mail.example.com \
  -e BOUNCEBUSTER_PROXY_FROM=check@example.com \
  -- ~/.local/bin/bouncebuster-mcp
```

In a password inside the address, write `@` as `%40`, `:` as `%3A` and `%` as `%25`.

The proxy provider can read every address it is asked about, because mail servers are asked without encryption. If the proxy fails, the server never connects without it: the result says `proxy_failed` and what is wrong.

## Compared with cloud email verification MCP servers

| MCP server | Where the check runs | You need |
| --- | --- | --- |
| BounceBuster | Your computer | Nothing up to 600 addresses a month |
| [ZeroBounce](https://www.zerobounce.net/mcp) | ZeroBounce's servers. Its local package calls the same API | Account, or API key |
| Hunter | Hunter's servers | Account |
| [Bouncer](https://www.usebouncer.com/email-verification-mcp-server/) | Bouncer's servers | Account |

The cloud servers work in the browser versions of ChatGPT and Claude, and some also score or find addresses. BounceBuster doesn't. Prices are on the [MCP page](https://www.bouncebuster.app/mcp).

## Files

- The cleaned CSV is your own file minus the invalid rows. Only UTF-16 files change encoding, to UTF-8.
- The cleaned copy keeps your other columns. The removed list has two, the address and the reason.
- If a cell holds several addresses, each one is checked. The row goes only if all of them are invalid.
- The server checks one column. If several look like email columns, it asks which one.
- If there is a title above the column names, or a row the server can't read right, it asks you to fix that first.
- If an address seems to be in the wrong column, the server stops and names the rows. Fix them, or tell the assistant they are right as they are, and it goes on (`accept_rows`).
- From `.xlsx` or `.xls` you get the first visible sheet as a new `.xlsx`, with values but no formulas, styling or merged cells. If other sheets hold something too, the answer says so.
- Addresses with an accent before the @ (`josé@example.com`) count as an invalid format, also when the mailbox exists.
- Each address is checked once. Repeated rows of a valid address stay.
- Full and disabled mailboxes are removed too. The reason says which, so you can put full ones back.
- Closing the client stops the check. The files are written at the very end.
- Is the desktop app version 2.4.0 or older? Quit it before a run or an activation. Those versions keep their own copy of the license and the monthly count while open, and can write it over the new one.

## Limits

- Catch-all domains accept every address, so their mailboxes can't be confirmed. They are kept and counted, not marked.
- The mailbox check needs outgoing port 25. Many home networks block it. The other checks still run and the result says so. A [proxy](#port-25-blocked-use-a-proxy) gets around it.
- Some large mail providers refuse to answer home connections. Those addresses are kept and counted as unclear.
- No detection of disposable addresses, role addresses or spam traps.
- It runs where the file is. ChatGPT in the browser can't start it. Claude in the browser needs Claude Desktop open on the same computer, and we haven't tested that.

## Privacy policy

DNS lookups contain the domain only. The mailbox check sends an address to the mail server that hosts it, and to nobody else unless you set up a proxy. The proxy provider can then read it too. Set `mailbox_check: false` to stop at DNS. Before a run it also connects to a Google, a Microsoft and a Yahoo mail server to see whether port 25 is open. They get no address. With a proxy it does the same through the proxy. No analytics. See the full [privacy policy](https://www.bouncebuster.app/privacy).

An agent with access to your files can still open the list itself. The server tells it not to. To be sure, deny it read access to that folder.

## About this repository

It holds the releases, the registry entry and the issue tracker. The source code is not public. Bugs, questions and refund requests: [open an issue](https://github.com/Oldharlem/bouncebuster-mcp/issues), and leave out license keys, receipts and list data.
