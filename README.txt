Little Faith Foundation Tracker – revised test build

This is a separate TEST build. Do not replace the live Netlify app until you have exported a fresh backup and tested this version.

Changes in this revision:
- Restores the original warm off-white / blue colour palette while retaining the redesigned desktop and mobile layout.
- Foundation target: 100 registered members by 1 July 2027. Registered membership and active participation are shown separately; active participation is based on attendance recorded during the current month.
- Player groups: Football (30), Ladies Netball (25), Under 15 Boys (15). Other members can be registered as Other / programme member and participate in other activities.
- Sports activity logging supports Training or Match and records Won / Lost / Draw so monthly match and win targets can be monitored.
- Monthly adult team targets: at least 3 Saturdays of attendance per player, at least 2 matches and at least 1 win. Team readiness checkboxes track uniforms for all players, at least two balls and at least one coach per team.
- Under 15 boys can be selected for sports and spiritual/Bible-study activities. Spiritual activity logging includes Bible story and scripture reference fields.
- Bible memorisation target is 10 verses per member. Coach notes can record understanding and practical application.
- Existing business and capital tracking features are retained from the prototype.

Data safety:
- The app retains localStorage key ffTracker. Records in the same browser origin can be read, but test the restored data carefully before deployment.
- This build does not add cloud synchronisation. Each browser/device has separate local data.
- Export a fresh backup from the live app before any replacement. Photos and any photo-service integration should be checked separately.


New in this revision:
- Adds a Visual Progress page to desktop navigation and mobile navigation.
- Shows live membership, active attendance, team roster, monthly attendance, match and win progress, spiritual development, verse memorisation and monthly activity counts.
- Progress figures are calculated from records in the app; no sample achievement data has been added.
- Team and Foundation membership totals overlap: players are also Foundation members and must not be added together.

PWA installability fix: manifest uses project-relative GitHub Pages paths and includes 192px and 512px PNG icons. Replace repository files with this package contents.
