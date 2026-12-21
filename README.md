# Mattie for Claude

Mattie finds a moment when your group of friends can all meet, and afterwards keeps track of who paid what. This plugin connects Claude to the Mattie server and adds a skill that walks Claude through the whole flow: make a group, ask everyone when they can, pick the best time, and settle the costs.

**In short, Mattie's tools can:** e-mail your friends (their answer link, and the invite once everyone has answered), make links that anyone who has them can open, delete your groups, requests, cost lists and account, and record repayments. They never move or hold money and never post anywhere on your behalf. The full list is under [What the tools can do](#what-the-tools-can-do).

Mattie is free to use. If it saves you a WhatsApp thread of 200 messages, you can [buy me a coffee](https://buymeacoffee.com/master.your.tasks).

## What's in this plugin

| Part | What it does |
|---|---|
| `.mcp.json` | Adds the remote MCP server `https://mattie.taskmastergpt.nl/mcp` (Streamable HTTP, OAuth sign-in with Google) |
| `skills/plan-with-friends` | Tells Claude how to use Mattie's tools, including how to read calendar screenshots itself and to ask before deleting or e-mailing |

The plugin has no code of its own. It runs nothing on your computer.

## What the tools can do

The plugin adds one remote MCP server (`mattie`, at `https://mattie.taskmastergpt.nl/mcp`) with 25 tools. Here is, in plain words, everything they can do besides reading your own Mattie data.

**Send e-mail to other people**

- `request_availability` and `add_to_request` make a personal answer link for each friend. With `send_emails: true` Mattie also **e-mails each friend their link**. Without it, nothing is e-mailed and you share the group link yourself.
- `get_request_status` and `submit_busy_times`: once everyone on a request has answered, Mattie **e-mails everyone, you included, the invite** for the earliest moment most people can make. This happens once per request.
- No tool sends WhatsApp, SMS or chat messages, or posts anything on your behalf.

**Make links that others can open (and stop old ones)**

- `request_availability` returns a group link for your group chat. Anyone with it can pick a name from the group and answer.
- `start_costs` returns a cost link. Anyone with it can add and change entries on that cost list.
- `make_invite` returns an invite link (add to Apple, Google or Outlook calendar). It stores and sends nothing.
- `new_share_link` and `new_cost_link` **replace** a link: the old link stops working.
- `set_my_payment_link` puts your own Tikkie or bunq.me link on a cost list, so everyone with the cost link sees it.

**Delete or remove** (each asks for your clear yes first)

- `delete_group` deletes a group you admin, with its open requests.
- `remove_group_member` removes someone from a group you admin, or lets you leave.
- `cancel_request` deletes a request, its answer links and everything people shared for it.
- `remove_cost_entry` removes one expense or payment from a cost list.
- `delete_cost_list` deletes a cost list with everything on it.
- `delete_my_account` deletes your Mattie account, requests, cost lists and group memberships.

**Money**

- `add_expense` and `record_payment` only write down who paid what, so the balances add up. Mattie **never pays, moves, holds or requests money**. Paying back happens outside Mattie, for example with someone's Tikkie link.

**Change data, no sending or deleting**

- `create_group`, `add_group_members`: make a group and add friends' names and e-mail addresses. This shares nothing yet and e-mails no one.
- `update_my_availability`, `submit_busy_times`: enter or correct busy times (for example ones Claude read from a calendar screenshot).
- `start_costs`, `add_expense`: start and fill a cost list.

**Read only:** `list_groups`, `list_group_members`, `list_requests`, `get_request_status` (apart from the one invite e-mail above), `find_meeting_times`, `get_costs`.

No tool changes who can access your calendar: a friend's calendar is read only after that friend says yes on their own link, for one request.

## Install

In Claude Code:

```
/plugin marketplace add Peccer/mattie-claude-plugin
/plugin install mattie@mattie
```

In Claude (web, desktop or mobile) you can also add Mattie as a connector by URL: `https://mattie.taskmastergpt.nl/mcp`.

The first time Claude uses a Mattie tool, you sign in with Google. Mattie only gets your name and e-mail address.

Setup guide, troubleshooting and more examples: <https://mattie.taskmastergpt.nl/en/claude>.

## Example prompts

- "Find an evening next week, Friday or Saturday, 3 hours, when my climbing crew is free."
- "Who still has to answer for the dinner?"
- "Here's a screenshot of Bob's calendar, put it in for him."
- "Split Saturday's costs: I paid €84 for dinner for all four of us, Anna paid €24 for drinks for her and Bob."

## Data and privacy

What the plugin sends, and where:

- **Only to Mattie** (`mattie.taskmastergpt.nl`), and only what a tool needs: group names, friends' names and e-mail addresses, the request window, busy times, and cost entries. Mattie never gets your conversation with Claude.
- **Calendars:** a friend's calendar is read only after that friend says yes on their own link, for one request, and only free/busy (no titles, places or guests). Google Calendar and Outlook (personal accounts) work, through their own sign-in pages; Mattie never sees a password. Anyone else, such as an iPhone user with an iCloud calendar, ticks the moments that suit them or sends a screenshot. Shared availability is deleted within 72 hours.
- **Screenshots:** Claude reads them, not Mattie. Claude sends only the busy times you checked, never the image.
- **Costs:** Mattie keeps the score and shows who pays whom. It never moves money. Cost lists are deleted 90 days after the last change.
- **Delete everything:** ask Claude "delete my Mattie account", or go to Account on the website.

Full policy: <https://mattie.taskmastergpt.nl/en/privacy> (English) or <https://mattie.taskmastergpt.nl/privacy> (Dutch, leading). Terms: <https://mattie.taskmastergpt.nl/en/terms> (English) or <https://mattie.taskmastergpt.nl/voorwaarden> (Dutch).

## Languages

Mattie's pages (the group link your friends open, the consent and cost pages, the website) are in Dutch and English. Every page has an NL / EN switch at the top, and a friend's browser language decides the first view. The setup guide is also available in Dutch: <https://mattie.taskmastergpt.nl/claude>.

## Support

Questions or a security issue: see <https://mattie.taskmastergpt.nl/.well-known/security.txt> or the contact link on <https://mattie.taskmastergpt.nl>.

## License

MIT
