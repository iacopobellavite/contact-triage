# Contact triage

Sort your phone contacts into four piles, one card at a time. It's for anyone whose address book has grown to hundreds of names, many of them forgotten.

## What it does

Import your contacts and each name comes up on its own index card. Put it in a pile:

1. **In touch**: close, you talk
2. **Reconnect**: you lost touch and want to fix it
3. **Dormant**: fine to let it rest
4. **Don't remember**: no idea who this is

You can add a note to any card, undo, skip, and stop whenever you like: your progress is kept. At the end, the List shows everyone by pile, with search, and exports to CSV. The Reconnect pile is the one to act on.

It only sorts a list of names. It never changes or deletes anything in your phone.

## How to use it

1. Download `index.html` and open it in a browser. There is nothing to install.
2. Import a `.vcf` export (iCloud, Mac Contacts or Google), a `.csv`, or paste one name per line.
3. Sort with the buttons or the keyboard:

| Key | Action |
|---|---|
| `1` to `4` | Put the card in a pile |
| `S` or `→` | Skip for now |
| `←` | Previous card |
| `Z` | Undo |
| `N` | Write a note |

Importing again adds new names and keeps what you've already sorted.

## Privacy

Your contacts stay in your own browser. The app has no server, no account and no tracking. From a contacts file it keeps only the names, not phone numbers or emails. The only thing it loads from the web is its fonts, from Google Fonts.

Clearing your browser data also clears your progress, so export a CSV if you want to keep it.

## How it's built

One HTML file with plain JavaScript and CSS. No libraries, no build step.
