# Discord card thread titles and attention marker

- A card thread title is only `#NN [State] title`. It is renamed only when the board status changes (router `syncCards`); the rename strips any old leading status emoji.
- Session state (working, waiting, done) is not written to a title on each change. Exception (user, 2026-12-06): a leading label shows time since last activity: `🔨` under 3 h, then `1️⃣`..`6️⃣` counting 24 h periods from the 3 h mark, then `💤` (new threads start `🔨`); renamed only when the label changes, at most 8 renames per thread per week. Discord limits channel renames (reportedly about 2 per 10 minutes, unverified).
- Attention (card `waiting:user` or in User review) is a bell reaction on the thread starter message. `board-tick` writes `_claude/state/board/attention.json` (card numbers); the router adds or removes the reaction. After a restart it checks the real reaction, so nothing is duplicated or left stale.
- Per-message reactions on user messages (seen, working, done) are separate and unchanged.
- Source: card thelenorith/work#62.
