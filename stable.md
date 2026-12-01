# 3.2.7

## ShiroA v3.2.7 Release Notes

PC_VERSION: v1.3.3

- Watch Party Host Preservation & Seamless Episode Switching: Added a 90s server Host reconnect grace period (`ownerUserId` restore), eliminated Next.js App Router room disconnects during PC episode changes, fixed WebSocket keepalive resets on traffic, and improved Rust gateway WebSocket upgrade tunneling
- Cross-Platform Source & Server Sync Fix: Normalized anime source identifiers (`ShiroA - OtakuDesu` <-> `otakudesu`) to stop source-reload loops, prevented premature `initPlayer()` playback of the old episode in Android `ExoplayerView` while switching episodes, removed invalid cross-platform server name errors, and silently auto-reconnected `NOT_IN_ROOM`
- PC Splash Screen UI & Donate Update: Fixed PC `.exe` splash screen version (`v1.3.3`), embedded high-res ShiroA logo + custom dark violet pill progress bar, and updated Android & PC donate links to `https://saweria.co/rennshiro`
- Retains all v3.2.6 multi-device Watch Party merging (`PC + HP` badges in 1 card), Guest streaming + login-gated room creation, and `shiromanga.my.id` gateway failover
