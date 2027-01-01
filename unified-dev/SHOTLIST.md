# Unified Dev: shot list

Screens to capture and their status. Where a shot is used lives in `posts/<post>/post.md`; search for the file name to find it.

- [x] `overview/01-main-window.png`: the whole window with a project open: sidebar with projects and workspaces, a transcript, the terminal and the changed files.
- [x] `git/01-diff-inspector.png`: a real diff an agent just produced, open in the inspector.
- [x] `agent/01-turn-running.png`: an agent mid-turn, with the Stop button visible.
- [x] `workspaces/01-parallel-agents.png`: 3 or 4 workspaces visibly running agents at the same time, with the sidebar as the focus.
- [x] `archive/01-safety-report.png`: the Archive confirmation listing what would be lost.
- [x] `settings/01-agents.png`: the Agents settings screen with the detected CLIs and the account each one is signed in to.
- [x] `workspaces/02-create-sheet.png`: the sheet for creating a new workspace, with the source picker.
- [ ] `agent/02-subagents.png`: RETAKE: a subagent summary line was painted over in the image. Needs a transcript where the agent spawned subagents and every line, subagent output included, is in English.
- [x] `archive/02-archived-list.png`: Home, Archived tab, with an archived workspace and its branch.
- [x] `archive/03-home-all.png`: Home, All tab, every workspace with its project and branch, one of them archived.
- [x] `git/02-branch-and-push.png`: a workspace with its branch bar (branch, pull request status, Create pull request) and the Push button.
- [x] `updates/01-update-alert.png`: Preview opened with `Tools/scenarios/software-update.json`: the update alert with the release notes, the Skip button, and Later as the default button.
- [x] `spend/01-spend-screen.png`: The spend screen in light appearance: the grouped form, columns ranked by cost, a month of bars with day labels.
- [x] `spend/02-by-account.png`: the spend screen with the By account section showing the Claude Code account and the Codex account, each with its own cost.
- [x] `agent/03-provider-switch.png`: a demo chat that started on Claude Code and continued on Codex, with the divider between the two visible in the transcript and the model menu showing the new provider.
- [x] `transcript/01-reply-card.png`: a passage of an agent's answer selected, with the reply card open next to it (quote and reply field), and one quote card already held above the composer. Demo project. NEEDED BY Wed 11/11 16:00
- [x] `transcript/02-selection.png`: an agent's answer with a selection running from a paragraph through a list and into a code block. Demo project. NEEDED BY Fri 13/11 08:00
- [x] `profiles/01-switcher.png`: the window on the Work demo profile, the sidebar switcher reading Work and only that profile's project (billing-sdk) in the sidebar and on Home. NEEDED BY Mon 16/11 08:00
- [x] `composer/01-account-menu.png`: the composer's model menu open with its Account section (demo accounts only, e.g. ada@lovelace.dev) and Change…
- [x] `composer/02-project-agents-default.png`: a demo project's settings, Agents pane, with Claude Code on the default account and the sentence saying every workspace and chat runs it.
- [x] `composer/03-account-picker.png`: the same pane with the Claude Code account popup open (Default account, ada@lovelace.dev).
- [x] `composer/04-project-agents-chosen.png`: the same pane after choosing ada@lovelace.dev, its sentence naming that account.
- [x] `composer/05-menu-shipping-rules.png`: the model menu in another workspace of the project, Account reading ada@lovelace.dev.
- [x] `composer/06-menu-flaky-order-test.png`: the model menu in a third workspace of the project, Account reading the same ada@lovelace.dev.
- [x] `canvas/01-editor.png`: a workspace's canvas tab with the floating toolbar, a few shapes, notes and a frame, and one comment pinned on the canvas. Demo project.
- [x] `canvas/02-text-inspector.png`: a text element selected on a demo canvas frame, with the inspector open (font, size, weight, colour, appearance, shadow, frame).
- [x] `canvas/03-shape-menu.png`: the shape tool selected and its menu open (Rectangle, Ellipse, Line, Arrow).
- [x] `canvas/04-pen-stroke.png`: a freehand pen stroke drawn around an element of the frame, pen tool active.
- [x] `canvas/05-comments-panel.png`: the Comments panel open with one comment and its Send, Edit and Delete buttons.
- [x] `canvas/06-png-export.png`: the notice after exporting, "Exported 1 frame to canvases/canvas.export", and the PNG listed in the files panel.
- [x] `settings/02-run-without-asking.png`: a demo project's settings, Workspaces pane, with the Run commands without asking switch for the orchestrator visible (on, the app's default). NEEDED BY Thu 19/11 08:00
- [x] `transcript/03-tasks-sheet.png`: the background tasks list with Running and Finished sections and the Clear button, and a finished command's sheet open with status, type, duration, command and output. Demo project. NEEDED BY Sat 21/11 08:00
- [x] `transcript/04-held-quotes.png`: three quotes from one answer held as cards above the composer, with a question typed below them. Demo project.
- [x] `transcript/05-paste-shape.png`: a selection across a list and a code block pasted into the composer, keeping the list numbers and code lines. Demo project.
- [x] `workspaces/03-orchestrator-sidebar.png`: a demo project in the sidebar with its orchestrator as the first row (accent connected-points glyph) and the workspaces it started indented under it (68a72b2).
- [ ] `agent/04-orchestrator-read-list.png`: an orchestrator workspace's transcript where a listed read (e.g. `git status`) was answered by Unified Dev on its own, and a command off the closed read list (e.g. `perl -0pi -e ...`) is waiting for the owner's approval. Demo project (8aad2f4, f93bb26).
- [x] `settings/03-workspaces-tab.png`: Settings, the new Workspaces tab, with "archive a workspace once its pull request merges" on and the archived-workspace limits (age and total size) visible (77c9a0b, 6dd62c8, 024d312).
- [x] `git/03-image-diff.png`: the diff inspector on a modified PNG, showing the before and after images side by side instead of "Binary content is not shown". Demo project (4dc900f).
- [ ] `updates/02-unsaved-edits.png`: Install and Restart asking first because of unsaved edits, naming the demo files with edits (1412ea0).
- [x] `transcript/04-run-shell-block.png`: an agent's reply with a bash code block, its run button, and the output shown under the block after it ran. Demo project (c42638d).
- [ ] `quota/01-grok-usage.png`: the menu bar usage panel showing Grok's quota for the current period and its plan, next to the other agents. Demo account only (dd37550).
- [ ] `quota/02-other-account.png`: the menu bar limits panel for an agent whose allowance ran out, offering the agent's other demo account, with the note about what switching costs (f809fd5).
- [x] `profiles/02-profile-accounts.png`: Profile Settings for a demo profile choosing between its own agent accounts and Unified's, with the profile's default account (#437).
- [ ] `profiles/03-title-bar-switcher.png`: the profile switcher now in the title bar beside the sidebar button, its menu open with two demo profiles (Work, Personal), sidebar open so the mark and name show (#484).
- [ ] `profiles/04-notification-bell.png`: the toolbar notification bell with its unseen count, the list open showing rows from two demo profiles (a finished turn, a quota running out) (#469).
- [ ] `profiles/05-github-login.png`: Profile Settings for a demo profile, GitHub section, choosing "own login" instead of Unified's and showing the demo account it is signed in as (#557).
- [ ] `profiles/06-cross-profile-card.png`: a demo workspace chat in Accept edits sending a message to another profile's orchestrator, with the owner's approval card for the crossing visible (#560).
- [ ] `inspector/01-side-conversation.png`: a side conversation open in the inspector next to the main transcript, started from a reply to a quoted passage. Demo project (#559).
- [ ] `quota/03-compact-popover.png`: the menu bar usage popover in the new compact rows: each provider card with its plan pill, one line per limit (bar, share used, time to reset), "+N more" on a folded provider. Demo accounts only (#555).
- [ ] `composer/07-alias-versions.png`: the composer's model menu listing Opus, Sonnet and Haiku each with the version the alias runs (read by a local probe, no paid turn). Demo account (#515, #516).
- [ ] `archive/04-kept-in-flight.png`: the notice after a pull request merged, saying the workspace was kept because another of its branches still has an open pull request or unpushed commits, naming them. Demo project (#591).
- [ ] `git/04-auto-fix-switch.png`: a demo project's settings with the per-project "Ask to fix" automatic switch for pull requests (off by default) next to the orchestrator switch (#483).
- [ ] `lessons/01-descriptors.png`: Ghostty next to the app with 12 demo workspaces open: `lsof -p <Unified Dev pid> | wc -l` and `launchctl limit maxfiles` on a build from develop, showing the descriptor count stays low (the watcher used to hold one per ancestor directory, 457 for 12 workspaces, and crashed the app) (#596).
- [x] `panes/01-split.png`: one tab split into a chat, a terminal below it and a browser beside it (View, Split Right and Split Down).
- [x] `notes/01-notes-tab.png`: a workspace's Notes tab open with a few lines of demo notes.
- [ ] `browser/01-agent-drives-page.png`: a browser pane beside a chat where the agent has read and clicked on a local demo page (scenario browser-agent-acts.json).
- [x] `settings/04-model-presets.png`: the model presets settings with two named demo presets.
- [x] `browser/02-chat-and-browser.png`: a chat on the left and a browser on the right, split in the same workspace, with the changed files beside them (replaces the resized site image app-browser).
- [x] `terminal/01-terminal-tab.png`: a terminal tab next to two chats and All changes, showing `git status --short --branch` for the workspace branch and the changed files on the right (replaces the resized site image app-terminal).

## Batch 23/11 to 6/12

- [x] `release-1-3/01-agents.png`: Settings > Agents on 1.3.x with every agent (Claude Code, Codex, Grok, Antigravity, Cursor, OpenCode) and demo accounts only; the Claude in Chrome switch visible on the Claude Code row. NEEDED BY Sat 28/11 20:00
- [x] `release-1-3/02-git-hosting.png`: Settings > Git Hosting pane (#655) with a demo GitHub account and a demo Bitbucket account for a profile. NEEDED BY Sat 28/11 20:00
- [ ] `bitbucket/01-pr-bar.png`: A workspace on a demo Bitbucket Cloud repository: the pull request bar with its Pipelines build status and the merge button with a strategy. Demo account only. NEEDED BY Wed 02/12 20:00
- [ ] `antigravity/01-chat.png`: A chat with the Antigravity CLI agent on a demo project, its model menu open. Demo account only. NEEDED BY Thu 03/12 20:00
- [ ] `workspaces/04-starting-points.png`: The new workspace sheet on a demo project with the starting point suggestions under the composer: a pull request waiting on the owner, an assigned issue and recent branches (#603). Demo data. NEEDED BY Wed 09/12 20:00
- [x] `transcript/06-confirm-invisible.png`: An orchestrator chat on a demo project: the native alert after pressing Run on a writing command that contains a zero-width joiner (the transcript strips a zero-width space before it reaches the button), showing the command with the character spelled out, its folder, the warning and the count (#629). NEEDED BY Thu 03/12 20:00

## Weekly check 20/11 (develop, 13/11 to 20/11)

- [x] `search/01-quick-search.png`: the quick search panel opened from Preview with the quick search scenario, searching "lamp": the scope segmented picker, workspace and transcript results across two demo projects, a profile row, a command with its shortcut, and the footer keys. Highlighted row on the accent (#688, fa9cad0, 134d26d).
- [x] `terminal/01-ansi-dark.png`: a workspace terminal in a dark window running a command that prints all 16 ANSI colours (e.g. a small colour test loop), every colour readable and blue a real blue (#628).
- [x] `terminal/02-ansi-light.png`: the same colour test in a light window, showing the terminal now follows its own appearance (#628).
- [ ] `transcript/07-chapters.png`: a demo chat with two or three messages pinned as chapters, the bookmark button at the top right of the pane open and listing them in order (#604).
- [ ] `transcript/08-fork-from-here.png`: a message's menu open with Pin as chapter and Fork from here, and (if possible in one shot) the new forked tab next to the source tab with the same title. Demo project (#604).
- [ ] `agent/05-account-divider.png`: a demo chat that switched between two accounts of the same provider, the divider naming the account it continued with (e.g. "Continued with Claude Code · ada@lovelace.dev"). Demo accounts only (#601).
- [ ] `profiles/07-reachable-setting.png`: Profile Settings with the "Reachable from other profiles" switch and its caveat, plus (separate shot is fine) the owner's card for a profile_list call from a workspace chat listing the open demo profiles (59d4893, 7c05def).
- [ ] `git/05-ci-jobs-running.png`: the pull request bar on a demo GitHub repository while checks run, naming the jobs in progress and how many are queued (#597).
- [ ] `lessons/02-conventional-squash.png`: lesson "1.3.0 lost its features in the changelog": Ghostty with `git log --oneline` showing squash subjects that are not conventional commits next to the merge step now asking for a conventional title (or the CI check refusing a non-conventional PR title). Demo repo, no real PR data (80a2e53, 1e337af, bb5fe25).

## Batch 12/12 - 25/12

- [x] `terminal/01-ansi-dark.png`: a workspace terminal in dark appearance printing all 16 ANSI colours (e.g. a colour test script or `ls --color` plus `git log --graph --color` on the demo repo), all readable (#628). NEEDED BY Sun 13/12 20:00
- [x] `terminal/02-ansi-light.png`: the same terminal and output in light appearance (#628). NEEDED BY Sun 13/12 20:00
- [x] `search/01-quick-search.png`: the quick search panel open over a demo project with a query typed: segmented scope picker, a highlighted row in the accent colour, and the footer keys with the escape glyph (#688). NEEDED BY Tue 15/12 20:00
- [x] `settings/03-grok-account.png`: Settings > Agents on a profile with its own demo Grok account signed in (email and name shown), next to Claude Code and Codex. Demo accounts only. NEEDED BY Thu 17/12 20:00
- [ ] `menu-bar/01-compact.png`: the menu bar usage popover in its compact layout (#555) with demo readings: one card per provider, one line per limit, a folded provider with +N more. Use the menu-bar-compact.json scenario. NEEDED BY Sun 20/12 20:00
- [ ] `inspector/01-side-conversation.png`: a demo chat with a side conversation open in the inspector (#559), a short question and answer in it, the main transcript next to it. English only. NEEDED BY Thu 24/12 20:00 Now possible from Preview with `Tools/scenarios/side-conversation.json`, which seeds the Side tab without a signed-in agent (#724, 181f550, 0ed1602).

## Weekly check 04/12 (develop, 26/11 to 04/12)

- [ ] `inspector/02-pull-request-tab.png`: the inspector's new Pull request tab (between Tasks and Checks) on a demo workspace whose pull request an agent opened: the Opened by section naming the agent, model, chat and workspace, and Tests the agents ran listing `swift test` as Passed with when it ran and how many times. Demo project only (#712, ee2c068, 334bd7f).
- [ ] `inspector/03-tests-not-seen.png`: the same tab on a second demo pull request with a failed run, a run whose exit was hidden (e.g. `swift test | tail` without pipefail, shown without a result) and a run marked stale because it started before the branch's last commit. If easier, the `--pull-request-provenance-probe` render of that case (#712, 2f1c44f, 564ea48).
- [ ] `lessons/03-tested-nothing.png`: lesson "a green exit is not a passing test": Ghostty on a demo project running `vendor/bin/phpunit --filter nothing` (prints "No tests executed!", exit 0) and `npx jest -t nothing` (all skipped, exit 0), next to the Pull request tab showing those runs as not seen instead of Passed. Demo repo only (5dea029, cdbf8ff, f3d09d2).

## Weekly check 11/12 (main, 03/12 to 11/12)

- [ ] `settings/05-agent-switcher-fits.png`: Settings > Agents at the default 850 pt window width, the agent switcher at the top with six equal segments (Claude Code, Codex, Grok, Antigravity, Cursor, OpenCode) fitting inside its row, the bound agent highlighted and the sidebar not clipped. Demo accounts only (#722, 59e7752).
- [ ] `lessons/04-voiceover-switcher.png`: lesson "swapping a SwiftUI picker for an AppKit control silently dropped its accessibility values": the same Settings > Agents screen with the VoiceOver caption panel (or Accessibility Inspector) on a switcher segment, reading the agent's name and its connection state. Demo accounts only (#722, 9c0a3e9).

## Weekly check 25/12 (main at v1.3.3, 17/12 to 25/12)

- [ ] `suggestions/01-setup-listed.png`: a suggested work card for a demo repository that carries its own git setup (e.g. a hook or an included config file): the card lists everything the folder can run, whole and with its text, with Add Anyway and Add Without Scripts. Demo repo only, no credentials (#792, #802, b9abd82, 8068bcd). Use `Tools/scenarios/start-project-card.json` or `suggested-work.json` if one fits.
- [ ] `suggestions/02-changed-since-approved.png`: the same demo project after its hook or config changed since Add Anyway: the card or alert saying it differs from what was approved and starting nothing (#802).
- [ ] `lessons/05-background-qos.png`: lesson "a default 'run in background' made every build slow": Settings with the "Run agents in the background" switch now off and its footer ("Agents and everything they start yield the processor to your other apps, and the builds and tests they run become much slower…"). If possible, Ghostty beside it with `taskpolicy -G` or Activity Monitor showing a demo agent's `swift build` at normal priority (#756, ae66b77).
- [ ] `lessons/06-streaming-flush.png`: lesson "a streaming reply got slower the longer it got": Ghostty running the stream layout probe (`Tools/transcript-click-probes.sh` stream-layout, or the app with `--stream-layout-probe`) on a build from main, showing the per-flush time of the last tenth staying close to the first tenths; a long demo answer streaming in the app beside it (d5023c5, 62b8c94, 0670e2f, dab9584).
- [ ] `about/01-about-panel.png`: the native About panel on 1.3.3: icon, name, version, build, copyright and the one line of links (Website, Release Notes, GitHub, Report an Issue, Acknowledgements) (#754, 0f60734).
- [ ] `about/02-acknowledgements.png`: the Acknowledgements window (Help menu or the About link): a section per package with version, source and licence as formatted text, HighlighterSwift and SwiftMath visible (the packaging script used to name three packages by hand and missed those two) (#754, #745, 998010c).
- [ ] `agent/06-choose-an-account.png`: a terminal chat on a demo project with no agent account chosen: the refusal shown inside its own pane with the "Choose an account" button (no app-wide alert), and if possible a second shot of the CLI started in that pane after choosing a demo account (#669, a4774c9).
- [ ] `spend/03-codex-long-context.png`: the spend screen on demo data with a Codex turn above 272,000 input tokens priced at the long context rate and cache writes counted apart from plain input. Use `Tools/scenarios/agent-spend.json` (ce939ca, 9dc50d7).

## Weekly check 01/01 (main at v1.3.4, 24/12 to 01/01)

- [ ] `composer/07-microphone-capsule.png`: a demo chat's composer with the microphone in its own capsule right before the send button (outside the agent settings, like the fast mode capsule), light appearance; if possible a second shot `composer/08-microphone-narrow.png` at the narrowest column in dark appearance, the capsule still fitting (#850, cd06d9e).
- [ ] `lessons/07-dictation-portuguese.png`: lesson "'um' is a hesitation in English and an article in Portuguese": a demo chat's composer after dictating in Portuguese "Cria um botão, se se pode, e diz-nos nos comentários", the text kept exactly as said (nothing dropped). If easy, a second shot `lessons/08-dictation-repeats.png` with English dictation "this is very very slow" kept while "the the button" is tidied to "the button" (#851, 0c890df, d6bc737, b9828c6).
- [ ] `archive/04-open-pull-request.png`: a demo workspace that opened a second pull request still open: its sidebar hover card (or the pull request bar) naming the open pull request, and Archive disabled with the reason. Demo repo only; `Tools/scenarios/pull-request-bar.json` may help (#849, c3f8989).
- [ ] `lessons/09-close-on-exec.png`: lesson "a terminal inherits every descriptor not marked close-on-exec": a workspace terminal tab in the app (build from main) running `lsof -p $$` showing only the shell's own descriptors and the tty, no app sockets or pipes; Ghostty beside it is fine for context (#836, e340c3e, 9fb4a9c, d7b24a8).
- [ ] `workspaces/05-running-accent.png`: the sidebar with a running workspace drawn in the system accent and an unread workspace/open pull request in its own separate hue. Use `Tools/scenarios/running-colour.json`. If possible a second shot `workspaces/06-running-accent-other.png` after changing the accent in System Settings (e.g. orange), the running mark following it (ff53cb8).
