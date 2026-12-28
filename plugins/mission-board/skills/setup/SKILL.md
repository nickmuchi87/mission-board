---
name: setup
description: Set up the kids' mission board, a private weekly learning board for children in Years 2 to 10. Use when someone asks to set up, create, start, install or get "the mission board", "my kids' mission board" or a weekly learning board for their children, asks for the link to their board, or wants to connect their school sheets or Google Drive to the board.
---

# Set up the kids' mission board

The person is a parent and may not be technical. Use short, plain sentences. Don't mention files, folders, code, databases, tools or capabilities. Don't ask for the children's names, years or PIN here: the board's own first screen asks for those.

The finished page is `${CLAUDE_PLUGIN_ROOT}/assets/index.html`. Create the person's own private artifact from it, exactly as it is. Never rewrite, shorten, restyle or retype it.

## Steps

1. **Look for a board they already have.** List their own artifacts and look for one titled "Kids mission board" (or a board they name). If there is one, don't make another: give them its link and stop. If they came to connect their school sheets or Google Drive, go to "School sheets from Google Drive" below. If they wanted the newest version, follow the `update` skill. Make a second board only if they clearly ask for one.
2. **Say what's about to happen**, in one line: "I'm making your own private board. If Claude asks for permission, choose Allow."
3. **Read the page file in full**, in parts if it is long, as publishing requires.
4. **Create the artifact from the file on disk**, using the artifact tool that sends files, so the page isn't retyped. If the tool only accepts files from the current folder, copy the page there first, unchanged. Use:
   - served path: `index.html`
   - title: `Kids mission board`
   - icon: `rocket`
5. **Turn on saving, mission writing and the Google Drive link.** Declare exactly these capabilities on the new artifact, using the version returned by step 4:
   `{"db": {}, "sample": {"images": true}, "mcp": {"servers": [{"server": "Google Drive", "tools": ["search_files", "read_file_content"]}]}}`
   Without this step the board can't save or write missions, so never skip it. Google Drive is only used if a grown-up turns it on in the board, and it only reads. The board works without it. If the artifact tool takes capabilities when creating, pass them there instead.
6. **Check it.** Read back the artifact's declaration and confirm that `db`, `sample` and `mcp` are all there and that it is private to its owner.

If this app has no tool for creating artifacts, say so plainly and ask them to try again in the Claude desktop app, signed in to their own account. Don't offer another way to host the page.

If a step fails, say which part didn't work in plain words. Never say the board is ready unless step 6 passed.

## Finish with

The link, then only this:

1. Open the link and bookmark it. Add each child and choose a PIN for the grown-ups screen. If Claude asks for permission on the page, choose Allow.
2. Keep the page open while the first missions are written. It takes a few minutes.
3. On each child's device, sign in to claude.ai with the same account and open the same link. Anyone using that device can also see your Claude chats.
4. When the school's weekly sheet comes, add it under Grown-ups and the missions will match it.
5. If a child is moving between years, pick a second year level, the split (fixed, or shifting by itself over a term) and the order when you add them, or later under Grown-ups, Change.

Add one last line: Claude checks its own answers but can still make mistakes, so look through the questions under Grown-ups for the first few weeks.

Then ask one question: "Is someone sharing the school's weekly sheets with you in Google Drive?" If they say no or aren't sure, say they can add sheets by hand, and can say "connect my school sheets" here any time. If they say yes, carry on below.

## School sheets from Google Drive

Go one step at a time and wait for them after each one. They do the signing in and press every Allow themselves. Never ask for a password or a code.

1. **The right Google account.** Ask them to check which Google account the folder was shared with. It has to be the one they connect to Claude. If they use another one, the person sharing the folder can add that address.
2. **Connect Google Drive.** If Google Drive tools already work here, skip this. If not, ask them to open Claude's settings, choose Connectors, then Google Drive, and sign in with that account. If you can show a button to connect it, show that instead.
3. **Check the sheets can be seen.** Search their Google Drive once, by title only, with `title contains 'What' and title contains 'week' and mimeType = 'application/pdf'`. Don't open, change or share anything, and don't list other files. The board needs "this week" or "next week" and the year level in the name, such as "What's on next week - Year 5".
   - Found some: say how many, and for which year levels.
   - Found none: say so plainly. Ask them to check that the folder shows under "Shared with me" in Google Drive with the same account, then search once more. The folder can also be empty in the school holidays. If it's still none, stop there: the board works without it.
   - Google Drive tools aren't here yet: they may only show up in a new session. Go on to step 4, because the board does its own check.
4. **Turn it on in the board.** Ask them to open the board, choose Grown-ups, enter their PIN, press "Use Google Drive", and choose Allow if Claude asks. The board then says "Connected" or what went wrong. Ask what it says.

Only say it's working once the board has said "Connected" or added a sheet. Then finish with: "That's it. When anyone opens the board, it looks for this week's and next week's sheets for each child's year level. In weeks without a sheet, missions come from the curriculum, and a sheet you add by hand is always used first."

If the page path above isn't a real path here, the page is at `../../assets/index.html`, counted from this skill's own folder.
