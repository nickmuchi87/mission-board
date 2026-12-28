---
name: setup
description: Set up the kids' mission board, a private weekly learning board for children in Years 3 to 10. Use when someone asks to set up, create, start, install or get "the mission board", "my kids' mission board" or a weekly learning board for their children, or asks for the link to their board.
---

# Set up the kids' mission board

The person is a parent and may not be technical. Use short, plain sentences. Don't mention files, folders, code, databases, tools or capabilities. Don't ask for the children's names, years or PIN here: the board's own first screen asks for those.

The finished page is `${CLAUDE_PLUGIN_ROOT}/assets/index.html`. Create the person's own private artifact from it, exactly as it is. Never rewrite, shorten, restyle or retype it.

## Steps

1. **Look for a board they already have.** List their own artifacts and look for one titled "Kids mission board" (or a board they name). If there is one, don't make another: give them its link and stop. If they wanted the newest version, follow the `update` skill. Make a second board only if they clearly ask for one.
2. **Say what's about to happen**, in one line: "I'm making your own private board. If Claude asks for permission, choose Allow."
3. **Read the page file in full**, in parts if it is long, as publishing requires.
4. **Create the artifact from the file on disk**, using the artifact tool that sends files, so the page isn't retyped. If the tool only accepts files from the current folder, copy the page there first, unchanged. Use:
   - served path: `index.html`
   - title: `Kids mission board`
   - icon: `rocket`
5. **Turn on saving, mission writing and the Google Drive link.** Declare exactly these capabilities on the new artifact, using the version returned by step 4:
   `{"db": {}, "sample": {"images": true}, "mcp": {"servers": [{"server": "Google Drive", "tools": ["search_files", "read_file_content"]}]}}`
   Without this step the board can't save or write missions, so never skip it. Google Drive is only used if a grown-up turns it on in the board, and it only reads. The board works without it, so don't ask them to connect it. If the artifact tool takes capabilities when creating, pass them there instead.
6. **Check it.** Read back the artifact's declaration and confirm that `db`, `sample` and `mcp` are all there and that it is private to its owner.

If this app has no tool for creating artifacts, say so plainly and ask them to try again in the Claude desktop app, signed in to their own account. Don't offer another way to host the page.

If a step fails, say which part didn't work in plain words. Never say the board is ready unless step 6 passed.

## Finish with

The link, then only this:

1. Open the link and bookmark it. Add each child and choose a PIN for the grown-ups screen. If Claude asks for permission on the page, choose Allow.
2. Keep the page open while the first missions are written. It takes a few minutes.
3. On each child's device, sign in to claude.ai with the same account and open the same link. Anyone using that device can also see your Claude chats.
4. When the school's weekly sheet comes, add it under Grown-ups and the missions will match it. If the sheets are in Google Drive, press "Use Google Drive" there and the board finds them itself.
5. If a child is moving between years, pick a second year level, the split (fixed, or shifting by itself over a term) and the order when you add them, or later under Grown-ups, Change.

Add one last line: Claude checks its own answers but can still make mistakes, so look through the questions under Grown-ups for the first few weeks.

If the page path above isn't a real path here, the page is at `../../assets/index.html`, counted from this skill's own folder.
