# Clarinet Quest 🎵

A phone web app that teaches a young clarinettist to read notes on the treble staff.

* Shows a written note (B♭ clarinet, written E3 to G6) and listens through the microphone.
* Hold the note steady for about half a second and the app checks it.
* If the note is right: points, streak bonuses, an extra star for playing in tune, confetti and badges.
* If the note is wrong: the staff shows the note he played (red) beside the goal (green), with the
  fingering diagram (orange = press) and step-by-step instructions for the goal note. It also
  recognises common mistakes, such as forgetting the register key.
* It adapts to his skill: 10 levels from open G/F/E up to altissimo. Weaker notes come up more often,
  and a level unlocks when every new note has been played correctly several times. If he struggles,
  he gets a few easier "confidence" notes.
* Progress is saved on the phone (localStorage). Settings (⚙️) let a grown-up change the level, the
  mic sensitivity, a "show note names" easy mode, and concert pitch (for testing on a piano).

## Running it

The microphone only works over **https** (or localhost), so host the folder on any static host,
for example GitHub Pages. Then open it on the phone and use "Add to Home Screen".

Add `?sim` to the URL to get tap buttons that pretend to play notes, for testing without a clarinet.

No build step and no dependencies: it is a single `index.html`, plus the Noto Music font from Google Fonts for the clef.
