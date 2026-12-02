# HIVERSE Features

This document lists the application's user-facing features and groups them by the context in which they are used. `Ctrl/⌘` means `Ctrl` on Windows/Linux and `Command` on macOS.

## Entry and hierarchy editing

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `N` | New entry | Opens a multi-row entry editor for adding one or more independent entries to the active version. |
| `Click` | Select entry | Activates an entry for editing and hierarchy operations. |
| `Shift + click` | Multi-select entries | Adds or removes entries from the current selection. |
| `Delete` | Delete selected entries | Deletes one entry or opens the bulk-delete choice for a selection. |
| `A` | Add child | Creates independent children under every selected entry in one operation. |
| `G` | Add parent / group | Wraps the selected entries in one new parent attached to their former parent. |
| `E` | Change entry value | Opens the editor for the selected entry's value and optional description. |
| `D` | Detach selected entry | Removes the selected entry from its parent and makes it a free treemap. |
| `M` | Merge entries | Combines at least two selected entries while retaining their existing descendants. |
| `S` | Split entry | Replaces one entry with multiple result entries and lets you assign each direct child. |
| `Double-click` | Edit entry | Opens the entry editor directly in the active treemap. |
| `Right-click` | Entry context menu | Provides add-child, add-parent, change-value, merge, split, detach, copy, cut, delete, and paste actions. |
| `Ctrl/⌘ + A` | Select all entries | Selects every entry in the active version. |
| `Ctrl/⌘ + C` | Copy entry subtrees | Copies the selected subtrees to the room clipboard. |
| `Ctrl/⌘ + X` | Prepare entry subtrees for cutting | Marks the selected subtrees for cut/copy behavior. Pasting into another version creates a copy and a separate deletion version in the source. |
| `Ctrl/⌘ + V` | Paste entry subtrees | Adds the clipboard subtree to the active version or selected destination version. |
| None | Add another row | Adds another name and optional description row to bulk entry creation. |
| None | Delete in place | A leaf entry can be deleted directly; entries with children use a choice dialog. |
| None | Keep, remove, or detach children | Bulk deletion can keep children under the former parent, delete the whole subtree, or detach children as free entries. |
<!-- | None | Validate drafts | All bulk-add and split rows must be valid before the corresponding version is created. | -->
| None | Hover entry | Briefly hovering shows the entry's complete name and description. |
| None | Label wrapping | Leaf labels wrap on words or hyphens; parent labels remain on one line and both truncate when space is insufficient. |
| None | Duplicate-value lines | Exactly matching values within a version are connected once per relationship, without arrowheads. |

## Treemap and drag context

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `Shift + wheel` | Zoom treemap | Zooms the focused version canvas without zooming the version graph. |
| `Shift + drag` | Pan treemap | Pans the canvas of the focused version. |
| `Ctrl/⌘ + drag` | Box selection | Selects entries whose tiles intersect the selection box in an editable version. |
| `Shift + Ctrl/⌘ + drag` | Extend box selection | Adds entries from the box selection to the existing selection. |
| Drag entry | Move hierarchy subtree | Dragging starts after slight pointer movement and previews the unchanged-size subtree above the layout. |
| Drag selected entry | Move selection together | Moves every selected subtree together without duplicating descendants. |
| Drop on entry | Attach subtree | Moves or attaches the subtree beneath the topmost valid entry under the pointer. |
| Drop on dragged entry, descendant, or empty space | Create or move free treemap | Cancels attachment so the entry becomes or remains a free top-level treemap. |
| `Shift + A` | Reset compare or merge view | Resets the comparison or merge treemap camera. |
| None | Cycle-safe dragging | Prevents moves onto the dragged entry or its descendants. |
| None | Drop cancellation | Until a move is committed, outside drops leave the layout and view unchanged. |
| None | Conflicting treemap packing | Cascade-moving treemaps are separated in the direction of a conflicting expansion. |
| None | Preserve unrelated overlaps | Manual overlaps not created by an attachment are preserved. |
| None | Fit moved layout | After a committed move, zoom fits the layout when possible while keeping the version card size fixed. |
| None | Virtualized rendering | Only nearby treemap tiles are rendered while complete tile, selection, drag, and copy data remains available. |
| None | Change highlighting | Colored outlines mark added, modified, hierarchy-changed, merge-result, and split-result entries. |
| None | Position-only change rule | Moving a treemap manually does not mark its entries as changed. |

## Version cards and graph navigation

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `1` | Focus active version | Animates the camera to the active version. |
| `2` | Focus neighborhood | Frames the predecessor, active version, and successor when present while retaining other visible versions. |
| `3` | Fit height | Fits the complete branch height and centers the active version horizontally. |
| `4` | Fit all | Frames all versions using the available canvas. |
| `+` or `=` | Next zoom preset | Steps toward the next larger graph zoom preset. |
| `-` | Previous zoom preset | Steps toward the next smaller graph zoom preset. |
| `Left Arrow` | Previous version | Navigates to the adjacent earlier version. |
| `Right Arrow` | Next version | Navigates to the adjacent later version. |
| `Up Arrow` | Timeline above | Navigates to the adjacent timeline above. |
| `Down Arrow` | Timeline below | Navigates to the adjacent timeline below. |
| `Page Up` | First timeline | Activates a version in the first timeline lane. |
| `Page Down` | Last timeline | Activates a version in the last timeline lane. |
| `Home` | First version in timeline | Activates the first version in the active timeline. |
| `End` | Last version in timeline | Activates the last version in the active timeline. |
| `Mouse wheel` | Zoom graph | Zooms the complete version graph. |
| Mouse drag on empty graph space | Pan graph | Moves the graph camera. |
| `Click` version | Activate version | Makes a version active without moving the graph. |
| `Double-click` version header, overview, or canvas | Activate and focus | Activates and frames a version at any zoom level. |
| `Double-click` active-version card | Focus active version | Frames the active version from the left sidebar. |
| `Right-click` version | Version context menu | Provides add-entry, tag, focus, center, compact, paste, and delete-version actions. |
| `Right-click` empty canvas | Canvas context menu | Provides graph-level focus and fit actions. |
| None | Lane-edge navigation | Lane arrows pan to the first or last non-root version in a lane without changing the active version. |
| None | Read-only low zoom | Low-zoom cards show action, tag, entry count, and treemap count instead of editable tile data. |
| None | Low-zoom preview | Hovering a summary previews the card's treemap; hovering a tag shows title and description. |
| None | Animated camera changes | Focusing a version and fitting the graph animate. |
| None | Offscreen indicators | Direction indicators show which entries are outside the current viewport. |
| None | Browser-resized layout | Cards and presets resize with the available window while preserving content and hierarchy. |

## Version menu and treemap layout

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `Shift + L` | Compact layout | Packs all treemaps into a compact overlap-free layout based on canvas dimensions. |
| `Shift + A` | Center all elements | Centers all elements of the active version in its treemap canvas. |
| None | Add entry to version | Adds a free entry directly to a version from its three-dots menu. |
| None | Center and fit treemaps | Frames all treemaps in a selected version. |
| None | Delete version and descendants | Removes a version branch after confirmation when allowed by history references. |
| None | Copy/paste into version | Pastes clipboard entries into a version from its context menu. |
| None | Version number indicator | Displays versions in `step.branch.subbranch` form, with collision suffixes where needed. |
| None | Preserve history numbers | Existing version numbers remain stable; deleted number ranges remain reserved. |

## Compare and merge

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `Shift + C` | Compare versions | Starts or closes the side-by-side comparison selection flow. |
| `Shift + M` | Merge versions | Starts or closes the merge selection flow. |
| None | Compare differences | Distinguishes additions, removals, edits, hierarchy changes, and position changes. |
| None | Toggle difference highlights | Shows or hides colored difference highlighting in comparison. |
| None | Pick merge sources | Deselects the active version and lets the user choose two versions in the selection panel. |
| None | Merge equal-step branches | Preserves selection order and continues a suitable lane. |
| None | Merge unequal-step branches | Merges from the higher-step version into the lower-step version regardless of selection order. |
| None | Preserve merge history | A merge keeps both source histories and creates midpoint-routed connectors to the result. |
| None | Place merge result | Places the result one step after the later source and reflows or creates lanes according to branch tips. |
| None | Merge preview | Shows an interactive result treemap alongside a depth-first source/target entry list. |
| None | Pick or omit entries | Controls whether individual source or target entries appear in the merge result. |
| None | Choose merge parents | Assigns a parent for each picked result entry. |
| None | Reorganize preview | Dragging the interactive merge preview changes result hierarchy and stays synchronized with the list. |
| None | Reset merge | Restores the initial merge preview without changing either source version. |
| Reset button | Reset merge result | Restores initial merge choices after preview edits. |
| None | Abort merge or close comparison | Cancels the operation and closes the comparison/merge workspace. |

## Search

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `Ctrl/⌘ + F` | Search versions | Opens search outside text fields. |
| `Esc` | Close search | Closes the search dialog or other active modal/popup. |
| None | Search all fields | Matches identifiers, tags, actions, entry names, and descriptions. |
| None | Search version number parts | Filters separately by step, branch, and subbranch. |
| None | Narrow by tag | Searches tag titles and descriptions. |
| None | Narrow by action | Searches version actions. |
| None | Narrow by entry text | Searches entry names and descriptions. |
| None | Recent searches | Stores the three latest queries and selected results locally. |
| None | Open search result | Activates and focuses the matching version. |

## Undo and redo

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `Ctrl/⌘ + Z` | Undo version creation | Removes the newest undoable version and returns to its parent. |
| `Ctrl/⌘ + Y` | Redo version creation | Restores a recently undone version. |
| None | Undo limitation | Only one undo/redo step is retained. |
| None | Clear redo | Creating another version, switching rooms, or reloading clears redo. |
| None | Synchronized undo/redo | Undo and redo changes are synchronized with collaborators. |
| None | Referenced-version protection | A version referenced by another version cannot be undone. |

## Rooms and collaboration

| Hotkey or gesture | Feature | Description |
|---|---|---|
| None | Change room | Lists locally saved rooms, creates an empty room, or joins by name or invite URL. |
| None | Delete saved room | Deletes an inactive local room after confirmation. |
| None | Copy invite | Copies a URL that opens the same shared room. |
| None | Room-local state | Versions, entries, metadata, clipboard, and interactions remain separate for each room. |
| None | Imported-room isolation | Imported rooms are local-only and do not connect or provide an invite after reload. |
| None | Collaborator list | Shows each user's assigned name, color, and active version. |
| None | Focus collaborator | Clicking a collaborator frames their active version without changing the local active version. |
| None | Independent collaboration state | Participants have separate active versions and selections. |
| None | Shared editing | Peers can edit or create branches from any version, including the root. |
| None | Host handoff | A departing host hands ownership to a connected peer; surviving peers can elect a replacement after unexpected loss. |
| None | Reconnect handling | A disconnected peer retries the existing room and is warned if reconnection fails. |
| None | Conflict resolution | Concurrent edits to different versions merge; simultaneous edits to the same version use deterministic last-writer-wins. |
| None | Branch following | When a peer creates a version, followers of its parent follow it; users elsewhere stay in place. |
| None | Deleted-branch following | If a viewed branch is deleted, participants move to the nearest surviving ancestor. |
| None | Connection status | The sidebar reports hosting, connected, or reconnection/error status. |
| None | Presence outlines | Active version cards show the outlines of participating peers. |

## Pings and communication

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `Alt + click` | Place ping | Sends a graph position marker to collaborators. |
| Ping control | Toggle ping mode | Turns ping placement mode on or off. |
| `Esc` | Exit ping mode | Cancels ping placement mode and dismisses popups. |
| None | Ping navigation | The Interaction Log and ping indicators navigate to the saved position. |

## Tags

| Hotkey or gesture | Feature | Description |
|---|---|---|
| `T` | Edit version tag | Opens the title and description editor for the active version. |
| None | Save or remove tag | Adds, updates, or removes a version tag. |
| None | Tag hover | Hovering a tag shows its title and description. |
| None | Branch tag behavior | Tags belong to individual versions and remain attached when that version branches. |
| None | Show tagged versions | Lists tagged versions and focuses the selected version. |
| None | Synchronized tags | Tags are synchronized with the room. |

## Interaction Log and replay

| Hotkey or gesture | Feature | Description |
|---|---|---|
| None | Sidebar Interaction Log | Keeps the ten latest room actions with navigable entry, version, and ping references. |
| None | Compact interaction log | The collapsed sidebar retains a compact clickable history of recent actions. |
| None | Export Interaction Log | Downloads a JSON recording with initial state, inputs, changes, browser dimensions, and participant identities. |
| None | Replay Interaction Log | Imports a recording into a replaceable local-only replay room. |
| Left/Right Arrow | Replay step navigation | Moves backward or forward through replay events outside text fields and modal controls. |
| Space control | Play/pause replay | Plays or pauses recorded timing. |
| Skip control | Next replay step | Advances to the next meaningful event. |
| Beginning/End controls | Replay boundaries | Jumps to the start or end of the recording. |
| Timeline control | Seek replay | Jumps to a selected replay event. |
| Speed control | Playback speed | Changes replay playback speed. |
| None | Replay validation | Validates participant sessions independently before playback. |
| None | Raw replay fallback | Failed validation downloads an unvalidated `-raw` recording and explains the issue. |
| None | Legacy replay dimensions | Older recordings accept the original width, height, and sidebar layout manually. |
| None | Replay scaling | Recorded graph and window positions scale to the current browser viewport. |
| None | Replay drafts and dialogs | Replays entry, deletion, merge, and tag drafts as well as cursor positions where recorded. |
| None | Replay privacy warning | Exports can contain entered text and cursor positions, so they should be shared carefully. |
| None | Interaction analysis | Provides user/action counts, action flows, graph heatmaps, and version activity maps. |
| None | Abstract interaction analysis | Groups related actions for analysis without changing the exported recording. |
| None | Inspect recorded events | Selecting a matrix cell or map area shows the underlying events. |

## Settings and appearance

| Hotkey or gesture | Feature | Description |
|---|---|---|
| None | Theme toggle | Switches between dark and light mode. |
| None | Sound mute | Mutes or unmutes local interface sounds. |
| None | Sound volume | Adjusts and saves local sound volume. |
| None | Branching toggle | Enables or disables creation from non-tip versions. |
| None | Branching rules | When disabled, merges require tips and creation from non-tip versions is blocked. |
| None | Export data | Downloads the room as a versioned self-contained JSON dataset. |
| None | Import data | Validates an exported dataset and creates a separate local-only room with a collision-safe name. |
| None | Storage compression | Compresses large local room snapshots to reduce browser storage use. |
| None | Room status and invite | Displays the current room, connection state, and copy-invite action. |
| None | Sidebar layout | Expands or collapses the left and action sidebars. |
| None | Tutorial | Opens an interactive, restartable tutorial that highlights controls and may require a click. |
| `Esc` | Close tutorial | Closes the tutorial guide. |

## Version naming and branch history

| Hotkey or gesture | Feature | Description |
|---|---|---|
| None | Hierarchical version names | Normal names use `step.branch.subbranch`; original branches start at subbranch `001`. |
| None | Fork increments | Only creating a new fork increments the subbranch part. |
| None | Collision suffix | A fourth numeric part distinguishes versions that share a name after concurrent edits or reused steps. |
| None | Migration | Existing saved rooms receive migrated version numbers when loaded. |
| None | Independent visual lanes | Version numbers are independent of graph lane placement. |
| None | Focused card progress | The active card indicates how many later versions exist or identifies the latest version. |

## Implemented run-time controls

| Control | Description |
|---|---|
| Start locally | Opens the saved room or creates a room automatically at startup. |
| Browser persistence | Stores room state locally in both development and deployed builds. |
| Root version | Starts empty and rejects imports or saves that place entries in the root. |
| Entry descriptions | Stores up to 400 characters and shows text on hover or in editor fields. |
| Version tags | Stores a title up to 120 characters and a description up to 2,000 characters. |
| Room names | Limits names to 80 characters and uses HTTP(S) room links for joining. |
