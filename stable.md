# 3.2.6

## ShiroA v3.2.6 Release Notes

PC_VERSION: v1.3.2

- Multi-Device Watch Party Merging: Logging in with the same AniList account on Android + PC shows a single combined member card displaying both PC & Smartphone badges instead of duplicate profile spam, with per-device host preservation and voice anti-echo filtering
- Guest Watch Party Access Control: Guest Mode can stream anime and join Live Rooms freely across Android and Web/PC, while creating a room now enforces AniList authentication (`LOGIN_REQUIRED`)
- Watch Party Episode & Source/Server Sync Fix: Fixed 5 cross-platform sync bugs across Server, Android, and Web/PC (normalized episode matching, in-place episode switching without dropping the WebSocket room, continuous episode/source/server propagation in `wp_state`/heartbeat, and queued seek/play sync on video ready)
- Gateway Discovery Failover: Improved automatic `shiromanga.my.id` gateway/port discovery and retry handling when VPS port 2223 or primary domains change
- Includes PC Desktop release `ShiroA-PC-v1.3.2.exe` & `ShiroA-PC.exe` (Web UI v3.2.6) and all 5 Android release APKs
