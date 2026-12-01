# Shandaar Card — Vercel deploy status

## Prepared (ready to deploy)
- Source: /home/hatch/workspace/your_files/shandar-card/shandar-card.html (15.6 MB export)
- Deploy dir: /home/hatch/workspace/shandar-card-deploy/
  - index.html (56,691 bytes; 0 data:image URIs left — only an empty favicon `data:,` placeholder)
  - images/asset-01.jpg … asset-61.jpg/png (61 files; logo asset-57.png kept as PNG with transparency, resized to 600px)
  - Total: ~4.8 MB (was 15.6 MB)
  - Verified: all 61 image refs resolve, "Shandaar Card" ×9, WhatsApp 923234765607 ×2
- Uploader: upload.py (one upload_file call per file, retries once, writes manifest.json, supports --resume)
- Target: project "shandaarcard" → https://shandaarcard.vercel.app (production)

## Blocker — Vercel team scope 403
- Every team-scoped API call fails: list_projects, get_team, upload_file (tested, 2 attempts, approval card was granted).
- Error: `403 forbidden — Not authorized: Trying to access resource under scope "saba-07ca". You must re-authenticate to this scope or use a token with access to this scope.`
- Team: slug "saba-07ca", teamId team_E0p0eHAzHTbFhZUgIVhWuHZ5 (user lahorigamers9100@gmail.com, Hobby plan, defaultTeamId = that team).
- Tried: token refresh (`vercel refresh`) — no change. `authorize_team_access` tool does NOT exist in this MCP server (177 tools listed, no authorize/sso tools). `authorize-url` refuses: connector already connected, must disconnect first (not authorized; Vercel's own guidance says do not ask the user to reconnect).
- get_auth_user works (user-level read), so the token itself is valid — it just lacks the team scope.

## To resume
1. Fix team access: re-authorize the Vercel connection with access to team "saba-07ca" (Vercel dashboard → team settings, or disconnect + reconnect the Vercel connector and select the team during OAuth).
2. Then run: `cd /home/hatch/workspace/shandar-card-deploy && python3 upload.py` (uploads all 62 files, writes manifest.json)
3. Then create the deployment with create_deployment: requestBody {"name": "shandaarcard", "target": "production", "files": [...manifest entries...]}
4. Verify with curl that https://shandaarcard.vercel.app returns 200 and contains "Shandaar Card".

## Uploads so far
- 0 files uploaded (index.html failed twice with the 403 above). manifest.json is empty/absent.
