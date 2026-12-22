# Soccer Manager change log

**Purpose:** a dated record of what Soccer Manager announces, so TBG 2 can track how its [behavioural baseline](tbg-2-sm-capability-map.md) moves.
**How to use:** newest entry first. Keep the announced changes separate from our own notes on what they mean for TBG.

---

## December 2026 — Christmas update

**Source:** Soccer Manager announcement, [Discord post](https://discord.com/channels/693414084770529372/1240677278023684157/1583090842200047690) (needs server access). Text supplied by David Marsden on 22 December 2026.

### Announced changes

**Desktop and mobile interface**

- Added a desktop zoom that switches between 90% and 100%.
- Repositioned the header appearance controls.
- Made "Player", "Club" and "Competition" links bolder and more readable.
- Improved navigation on iPad in portrait, search results in particular.
- Added side-by-side squad and pitch layouts at tablet resolutions.
- Improved tactical controls on narrow/portrait screens.
- Made the "Next Fixture" and "Last Fixture" cards more compact.
- Removed the "Squad Summary" from the overview of your own club.
- Updated the homepage banner for the Christmas 2026 update.
- Improved language selection on desktop, and resolved some issues with the choice not persisting.
- Fixed accented characters and HTML entities in translated help content.

**Account and technical**

- Improved the password reset flow.
- Resolved some login compatibility issues.
- Added backend validation so a failed password change cannot replace a working password.
- Improved the handling of private messages.
- Fixed some PHP errors caused by missing newsfeed data.
- Updated the download links for the test Android APKs.

**Beta game world**

- Added the ability to switch between 2D and 3D match engines.
- Improved camera movement and replay transitions.
- Improved the visuals of stadiums, stands and the surrounding roads and scenery.

### Notes for TBG

These are our reading, not Soccer Manager's words.

- **Squad and pitch side by side on tablet.** Relevant to the Squad and Team & Tactics surfaces: picking a team without switching screens is now part of the baseline on tablet.
- **Tactics on narrow screens.** Soccer Manager is still working on portrait tactical controls, so TBG should test this flow on a phone as well as on desktop.
- **Compact fixture cards, no own-club Squad Summary.** The club overview is getting shorter. Worth weighing when deciding what earns a place on Home.
- **Clear entity links.** Player, club and competition links need to stand out wherever they appear.
- **2D and 3D as a choice.** The beta lets managers pick the match view. The announcement does not say whether the choice affects results.
- **Account safety.** A failed password change must never invalidate the working password. TBG's own account flows should have a test for this.
