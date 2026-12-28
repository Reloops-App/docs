---
name: reloops
description: Use when an agent needs to work with Reloops (reloops.app), the workspace where creative teams store, review and approve files. Covers reading client feedback, seeing the frame a client drew on, replying, marking notes completed, uploading versions, organizing projects and files, collections and share links, through the hosted MCP server, the local @reloops/mcp-server package, reloops-cli or the public API. Trigger on requests like "work through the client's comments", "what did the client circle", "upload this as version 3", "what's waiting on approval", "make a share link" or "connect Reloops to Claude".
metadata:
  version: "2.0"
---

# Working with Reloops

Reloops keeps files in this order: workspace, project, folder, asset. Each asset holds a stack of versions. Comments belong to one version. A share link lets a client review without an account.

## Connect

| How | Use it when |
| --- | --- |
| Hosted MCP server: `https://api.reloops.app/functions/v1/mcp` | The assistant supports remote connectors. Sign in with OAuth, or send `Authorization: Bearer reloops_live_...`. |
| Read-only MCP server: `https://api.reloops.app/functions/v1/mcp/readonly` | The agent should only read and report. It serves 22 of the 46 tools and can't change anything. |
| Local MCP server: `npx -y @reloops/mcp-server` with `RELOOPS_API_KEY` | The agent reads or saves files on the user's computer. |
| `reloops-cli` with `RELOOPS_API_KEY` | Scripts, scheduled jobs and CI. |
| REST API: `https://api.reloops.app/functions/v1` | Anything custom. |

Only owners and admins can connect an app or create a developer key. Every connected app gets its own key. Revoking that key ends its access on the next request.

## Work through client feedback

1. Find the open notes with `reloops_list_feedback`. It covers a workspace, project, folder or file.
2. Read one note and its replies with `reloops_get_comment`.
3. Call `reloops_get_frame` before you change anything. It returns the video frame, PDF page, image or website capture with the client's drawing on it. Audio has no picture, so use the timestamp.
4. Make the change in the user's own tools. Reloops doesn't edit files.
5. Upload the result as a new version of the same asset, not as a separate file.
6. Reply with what changed, using `reloops_create_comment`.
7. Mark the note completed with `reloops_update_comment`. The same tool reopens it.

Finish by telling the user which notes are done and which still need a person. `reloops_feedback_stats` counts open and completed notes by file, version and author.

## Upload a file

| Where the file is | What to do |
| --- | --- |
| At a public URL | `reloops_upload_asset` with `source_url` |
| Small, and you hold its contents | `reloops_upload_asset` with `content_base64` and `file_name`, up to 100 MiB |
| On the user's computer, and you can run shell commands | `reloops_start_upload`, run the command it returns, then `reloops_complete_upload`. Up to 512 MiB. |
| On the user's computer, with the local server | `reloops_upload_asset` with `file_path` |
| Larger than 512 MiB | Ask the user to upload it in Reloops, where the limit is 5 GB. |

`reloops_get_processing_status` tells you when the preview is ready.

## Rules

- Confirm the workspace and project by listing them before you write.
- Ask before you delete. Deleting a folder or a version stack removes everything in it, and deleted files can't be restored.
- Set a file to **Approved** only when the person who approves it has said so.
- You can edit only comments you wrote. You can mark anyone's note completed.
- Check whether a link should allow comments and downloads, and when it should expire, before you create it.
- Never print a developer key in a log, a comment or a reply.

## What isn't possible

- Deleting comments through MCP
- Deleting a project. Change its status with `reloops_update_project` instead.
- Semantic search through the public API. It falls back to text search, so search with words that are likely in the name, tags or description.
- Reviewing Office, Photoshop or Illustrator files directly. Export them to PDF or an image first.

## Every MCP tool

| Tool | What it does |
| --- | --- |
| `reloops_list_workspaces` | List workspaces the API key can access |
| `reloops_create_workspace` | Create a new workspace |
| `reloops_list_members` | List teammates by name and role, for assigning and mentioning |
| `reloops_get_access` | Show which organization and workspaces this connection can reach |
| `reloops_list_projects` | List projects, optionally scoped to a workspace |
| `reloops_create_project` | Create a project in a workspace |
| `reloops_get_project_tree` | Get a project's full folder/asset tree |
| `reloops_update_project` | Rename a project or set its status (Reloops has no hard project delete) |
| `reloops_list_folders` | List a project's top-level folders |
| `reloops_create_folder` | Create a folder in a project |
| `reloops_delete_folder` | Delete a folder and everything inside it |
| `reloops_update_folder` | Rename a folder or move it inside the project |
| `reloops_bulk_move_folders` | Move multiple folders to another project (same workspace) |
| `reloops_list_assets` | List assets by project, or list/search (keyword or semantic) by workspace |
| `reloops_get_asset` | Get one asset's full details |
| `reloops_update_asset` | Update an asset's status, metadata, folder, or assignment |
| `reloops_list_asset_versions` | List every version in an asset's stack |
| `reloops_stack_asset_version` | Attach a standalone asset as a new version of another |
| `reloops_reorder_versions` | Reorder a version stack, or split a version into its own file |
| `reloops_delete_asset` | Delete a single asset/version |
| `reloops_delete_asset_stack` | Delete an asset and every version stacked on it |
| `reloops_bulk_move_assets` | Move multiple asset stacks to another project (same workspace) |
| `reloops_bulk_copy_assets` | Copy multiple asset stacks to another project (same workspace) |
| `reloops_upload_asset` | Upload a file as a new asset or new version (local: a file path; hosted: a public URL or base64) |
| `reloops_download_asset` | Download an asset (local: saves the file; hosted: returns a download link) |
| `reloops_start_upload` | Get a one-time upload command for a file on your computer, for agents that can run shell commands |
| `reloops_complete_upload` | Finish that upload and create the file or new version |
| `reloops_get_processing_status` | Check whether a file's preview and other processing is done |
| `reloops_list_comments` | List a file's review comments with their timestamp, author, drawing description, page or website element, and open or completed state |
| `reloops_create_comment` | Leave a comment, with an optional timestamp, PDF page, reply, @mention, or drawing (box, arrow, line, freehand) |
| `reloops_get_comment` | Get one comment with its replies and full context |
| `reloops_get_frame` | See the exact video frame, PDF page, image or website capture a comment is about, with the reviewer's drawing on it |
| `reloops_update_comment` | Mark feedback as completed, reopen it, mark a website comment as fixed, or edit the agent's own comment |
| `reloops_list_feedback` | List feedback across a workspace, project, folder or file, filtered by state, date or text |
| `reloops_feedback_stats` | Count open and completed feedback by file, version and author |
| `reloops_search` | Search projects, folders, files and feedback at once |
| `reloops_create_share` | Create a public share link for an asset or collection |
| `reloops_list_shares` | List existing share links |
| `reloops_revoke_share` | Revoke a share link |
| `reloops_list_assigned_reviews` | Poll the review queue assigned to this API key |
| `reloops_list_collections` | List saved collections in a workspace |
| `reloops_create_collection` | Create a filtered collection over a workspace/project/folder |
| `reloops_get_collection` | Get a collection's saved configuration |
| `reloops_update_collection` | Rename or reconfigure a collection |
| `reloops_delete_collection` | Delete a collection (not its underlying assets) |
| `reloops_list_collection_items` | Resolve a collection's filters and list its actual assets |

The MCP server is in beta, so tool names can still change before version 1.0.

## Read more

- [MCP server setup and troubleshooting](https://docs.reloops.app/developers/mcp-server)
- [CLI and public API](https://docs.reloops.app/developers/reloops-cli-and-public-api)
- [Agent identities and developer keys](https://docs.reloops.app/developers/ai-agents-and-developer-keys)
- [What an agent sees in client feedback](https://docs.reloops.app/questions/can-an-ai-agent-see-client-feedback)
- [How to limit what an agent can do](https://docs.reloops.app/questions/how-do-i-limit-what-an-ai-agent-can-do)
- [Plans and prices](https://www.reloops.app/pricing.md)
- [Every docs page](https://docs.reloops.app/llms.txt)
