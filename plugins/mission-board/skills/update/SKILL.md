---
name: update
description: Update an existing kids' mission board to the newest version while keeping every child's progress. Use when someone asks to update, upgrade, refresh or fix their mission board, or to get the latest version of it.
---

# Update the kids' mission board

The person is a parent and may not be technical. Use short, plain sentences and don't mention files, code or tools.

The newest page is `${CLAUDE_PLUGIN_ROOT}/assets/index.html`. The children's progress is stored with their existing artifact, so the update must go into **that same artifact**. Creating a new one would start them from zero. Never delete the old board, and never change or clear its stored data.

## Steps

1. **Find their board.** List their own artifacts and look for "Kids mission board", or the one they link to. If there are several, ask which one. If there are none, offer the `setup` skill.
2. **Compare versions.** Both pages have `<meta name="mission-board-version" content="...">` near the top. Compare them part by part as numbers (1.10.0 is newer than 1.9.0), and only go on if the plugin's number is higher. If the numbers match, their board is as new as the installed plugin: say so and stop. If their board's number is higher, never replace it, because that would take features away: say their board is already newer than the installed plugin and stop. In either case, if they were told a newer version exists, explain that the plugin itself has to be refreshed first: update "mission-board" under Customize > Plugins, start a new session, then say "update my mission board" again. If their page has no such line, it either came before version numbers or isn't a mission board: carry on only if it is clearly the mission board.
3. **Check for their own changes.** If their page has been customised, say that the update would replace those changes and ask before going on.
4. **Read the new page file in full**, in parts if it is long, as publishing requires.
5. **Set what the board may use, before sending the page.** Read the declaration. If it isn't exactly this, declare it, keeping the page as it is:
   `{"db": {}, "sample": {"images": true}, "mcp": {"servers": [{"server": "Google Drive", "tools": ["search_files", "read_file_content"]}]}}`
   Google Drive is only used if a grown-up turns it on in the board, and it only reads.
6. **Send the new page to the same artifact** from the file on disk, exactly as it is, as `index.html`, giving the artifact's slug and its live version, read again after step 5. If the tool only accepts files from the current folder, copy the page there first, unchanged. Leave the title, icon and sharing as they are.
7. **Check it.** Read back the declaration. It must still match step 5 exactly. If any part is missing, declare it again.

Finish with one line: the board is updated, the link is the same, and the children's progress is still there. Ask them to reload the page. If a step failed, say so plainly instead.

If the page path above isn't a real path here, the page is at `../../assets/index.html`, counted from this skill's own folder.
