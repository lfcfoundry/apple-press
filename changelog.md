# What's new in Apple Press

The newest changes are first. The version number is at the bottom of the page. The full, detailed list of changes and tests is kept separately by the people who build the game.

**Tested in:** the newest build, 2026.12.24.1940, passed a full-storage save check in Firefox 158.0, ungoogled Chromium 156 and WebKitGTK 2.54.5, one at a time. The last full check set was build 2026.10.29.2010: full checks in ungoogled Chromium 155.0.8059.39-1 and a screen-picture comparison that also covered Firefox 158.0 and WebKitGTK 2.52.6.

## December 31

- The links to our other games can no longer be opened around the Grown-ups door with a middle click, a long press or "open in new tab".
- The slow-moment note (Save & load, "Copy note") now also keeps errors that happen while the game starts.
- Your newest progress now survives a crash, even if the browser is slow or unable to open its second copy of your save.

## December 24

- Changes are now kept when the storage our apps share in the browser is full.
- After "Show me around" closes, the keyboard focus goes back to How to play instead of jumping to the apple.
- The smallest copy of the game is up to date again.

## November 22

- The readable source now matches the current game (build 2026.10.31.2352), not just the October 24 version. Nothing in the game changes.

## November 21

- The readable source of the game is now in the open: the `source/` folder holds the game's files and the steps to build it. It is the October 24 version; a formatted copy of the current page is next to it for reading until the last week of changes is rebuilt. Nothing in the game changes.

## October 31

- The sticker book opens and turns pages faster: each sticker now copies only the apple face and hat it shows, not every face and hat. Reopening the book went from about 56 to 17 ms in Chromium, 26 to 16 ms in Firefox and 90 to 33 ms in WebKitGTK. It looks exactly the same.
- The game file now uses only plain characters: the few emoji, arrows and curly quotes inside it are written as codes the browser reads back as the same characters. Nothing looks or plays differently. Chromium can then keep the page text at half the size, and the page used about 1.4 MB less memory (90.6 to 89.2 MB).
- The small copy now unpacks the game with the browser's own built-in reader where the browser has one, and the old way elsewhere.
- The game now lets go of the curtain pictures it painted in advance for the next stage once they are finished, which frees about 8 MB of memory in a long session. Nothing looks or plays differently.
- The apple now holds still too after 30 seconds without a touch (its bobbing, glow and blinking, and the golden apples' sparkles), together with the scene. Touch anything and it moves again. In Chromium the page's work while resting dropped from about 125 to about 63 ms of every second.
- Your newest saves now survive a crash: each save is also kept in the browser's own database, and if the browser is killed or crashes, the game starts once more from the newer copy. In a hard-kill test in Chromium, a kill 3 seconds after the last taps used to bring the game back at 16 apples out of about 93; it now comes back at all 93.
- The background scene and the falling petals now hold still after 30 seconds without a touch, and while a card is open over them (the first-time tour, the Grown-ups door). Touch anything and they pick up where they stopped. In Chromium the page's work with the tour open dropped from about 306 to 178 ms of every second, and about 388 to 244 ms after a minute of waiting with no card.

## October 29

- Fixed a 1-pixel sideways wobble in WebKitGTK at 768 pixels wide (a tablet held upright): the background scene was a hair wider than the page and the page could be nudged sideways. It no longer can.

## October 24

- The Grown-ups door and the first-time tour now run on the shared LFC Foundry code (grown-ups-door 1.0.0 and spotlight-tour 1.1.1) instead of the game's own copies.
- On a slow device, the game now also holds the moving background still once it has switched to lighter effects by itself.

## October 23

- Two hidden buttons for grown-ups and testers: tap five times quickly in the top-left corner and a small panel opens with Save speed report and Save error log.
- The slow-moment note in Save & load now runs on the same shared code as the new buttons. It keeps the same list of up to 30 notes.

## October 22

- Safari, WebKitGTK and GNOME Web: tapping the apple runs about 40% smoother at late stages, because the game title is now drawn once instead of again on every tap. It looks exactly the same. Chrome and Firefox are unchanged.
- Fixed: the smoother popup outline added for Safari and GNOME Web was also showing up in Chrome by mistake. Chrome has its old outline back; Safari, GNOME Web and Firefox keep the lighter one.
- Safari, WebKitGTK and GNOME Web: the floating +N numbers and combo words now draw their outline the way Firefox already does, so tapping runs about 17% smoother in WebKitGTK and about 18% in GNOME Web.
- The scene pieces that float behind the game are now set up in three short steps after the first screen, instead of one longer pause, so the game stays smooth while they appear.
- The first screen shows a little sooner: setting up the stage curtains now waits until the first screen is showing.
- Firefox: the Disco Fever light-beams picture is now drawn by the page itself, once, in a background helper right after the first screen, instead of being stored in the file.
- The glow behind the combo counter is smaller (half as wide and half as tall), so tapping at deep stages is lighter for the page to draw.
- The stage curtains are now painted in a background helper instead of on the page's main thread, so the page does less work while a stage changes.
- Firefox: Disco Fever runs about 2.9 times faster after you catch the apple (12.8 to 37.0 FPS, higher is better). The spinning light beams are now one picture made ahead of time.
- Tapping in Chromium runs about 12% more frames per second at a deep stage (71 to 79 FPS, higher is better) with fewer slow frames (10.2% of frames to 7.3%), because the game no longer makes the browser re-measure the page several times 

## October 19

- Tapping is smoother in Chromium: about 4% to 10% more frames per second at a deep stage (higher is better; 51 to 56 FPS in one test, 107 to 112 FPS in another), and far fewer slow frames (1.4% of frames to 0.4% in the second test).
- The first screen shows sooner. The first game picture now appears 17 to 213 ms earlier depending on the browser (about 9% to 60% sooner: Chromium 195 to 178 ms, Firefox 180 to 146 ms, WebKitGTK 356 to 143 ms, GNOME Web 231 to 157 ms).
- The game's page rules now also allow small background helpers made on the spot. Nothing in the game uses them yet and nothing can reach the internet; this only makes room for later speed-ups.

## October 18

- The velvet stage curtains are prepared about 1.3 to 1.6 times faster (one curtain half takes 16 to 24 ms instead of 26 to 36 ms), with exactly the same picture.
- This list is now short and plain.

## October 17

- Floating numbers and combo words run about 1.1 to 1.2 times faster in Firefox, with fewer choppy moments. Other browsers look and run the same.
- Save & load now opens with one tap. Before, it needed a 3-second hold and a drag.
- A new smallest copy of the game is available for sending to a friend: 197,840 bytes, about 28% smaller than the small copy.
- The curtains between stages are smoother in the early stages, most of all on slower phones, and a curtain can no longer get stuck over the promotion card.
- Safari and other WebKit browsers now get the smoother curtains too.
- On a phone, the top bar with your counters no longer slides away when you scroll to the end of the upgrades.
- The small apple in the top bar no longer flies back and forth when you scroll right at the edge, and it can no longer freeze mid-flight.
- Turning Vibration on gives a stronger test buzz that is easy to feel.
- Saving and loading got a little faster, with the same saves as before.

## October 16

- New Rest button: saves your game and shows a calm card while everything waits until you tap Keep playing.
- On a computer, press B to buy the cheapest upgrade.
- A small "Saved" note appears now and then after the game really saves.
- A Vibration button in the footer turns buzzing off on phones that can buzz.
- Save & load has a Share save code button where your device offers sharing.
- The welcome-back note now tells you when helpers worked the full 8 hours while you were away.
- The footer links to our other games and to the source now open the right pages.

## October 15

- The game now shows our LFC Foundry license notice, and the footer link to the free game code works again.

## October 14

- The apple counts the moment you touch it, not when you lift your finger.
- If your device asks for less motion, a small bar offers to switch to Calm. The game never switches by itself.
- Start over, Save & load and the links to other games now sit behind a hold-then-drag door for grown-ups.
- A new player who goes quiet for 20 seconds gets a small hand that shows where to tap.
- After you start over, an Undo note stays for ten seconds so a mistake can be taken back.
- A dot shows on Save & load when you have no recent backup, and the panel says how old your last backup is.
- If the game is open in two tabs, only one saves, so they can no longer overwrite each other.
- On a phone, the back swipe closes the top pop-up instead of leaving the game.
- Buttons and pop-ups stay readable in high-contrast mode.
- Hats, helmets and props have their shading and shadows back, and the chef's hat, medical mask and viking helmet were redrawn.
- Finishing the last stage no longer makes the game stutter on phones.
- On a computer, letting go of the mouse outside the window no longer leaves the apple pressing.
- The footer now says: no money, no ads, no accounts, and nothing leaves your device.

## October 13

- A Buy switch above the upgrades: x1, x10 or Max.
- Under the next upgrade you cannot afford yet, a note says about how long until you can.
- A Slow-moment note on Save & load keeps the last 30 slow moments on your device only, and a grown-up can copy it. Nothing is sent anywhere.
- The small apple in the top bar glows and bounces when a special apple flies by while you look through the upgrades.
- Special apples are lighter to draw while only part of the play area shows, which fixes the slowdown when one arrived mid-scroll.
- The promotion card's bonus shop is folded away until you tap it.
- The right curtain no longer jumps a hair just before the curtains part.

## October 12

- Fixed: the curtains could stay shut for good if progress dropped while they closed (for example from a poison apple).
- Fixed: every press failed partway through on the last bonus stage.
- Fixed: helper pop-up numbers were tripled or quintupled during a press boost, though what they earned was not.
- Fixed: starting a new run now clears special apples still flying from the old one.
- Time a phone or background tab spends frozen now counts at the away rate (at most 8 hours), like reopening the game.
- Fixed: the curtains could glitch on phones.

## October 8 to 9

- A small game logo sits beside the stage bar.
- When the big apple scrolls out of view on a phone, it shrinks into a small apple in the top bar and grows back when you scroll up.
- A version number shows at the bottom of the page. Every new build gets a new one.
- A first-time tour for new players, written for children about 6 years old: 18 short steps with simple words. Finishing it sends a golden apple floating by as a gift.
- The first adventure is shorter: a new game ends after stage 6 with "The Orchard Is Famous!". Start again opens up the full 13 stages.
- A gentler ending: the celebration card comes first, with a "See my story" button.
- The bonus shop's Auto Clicker now costs 35 credits (was 7) and Robot Arm 100 (was 16).
- Smoother curtains and presses: the next stage's curtain paints about five times faster, and the background petals, fireflies and stars use less power.
- The game file is about 28 KB smaller from the fonts alone, and a small self-opening copy for sending (266 KB instead of 647 KB) was added.
- Fixed colors: curtains and progress bars on several stages now match their stage colors, and stage 3's curtains are no longer nearly black.
- Fixed: a see-through strip under the closing curtains, the Cider Mill chimney, the stage 8 backdrop glow, and the tour lighting up the whole shop.

## October 5 to 7

- Hold your finger on the apple to press 5 times a second, with combos building as you hold. A Hold to press switch turns it off.
- Save backup: copy a save code or download a save file, then load it on any device.
- Safer saving: the game never writes a broken save, keeps a backup copy, and saves whenever you switch away.
- Each of the 13 stages has its own color for the apple, the curtains, the promotion glow and the buttons.
- Velvet stage curtains close and part as you fly through to each promotion.
- Promotion celebrations with confetti cannons, sparkle bursts and turning sun rays, and the card now drops in gently.
- Many fixes for stutter in promotions, big combo announcements and the later stages.
- Fixed: the title screen turning black in dark mode on Android phones, and its fonts and props jumping around on load.
- New costumes, and hats and helmets with soft shading.
- A taco, a sombrero, a cactus and maracas for Cinco de Mayo.
- The player file is 16% smaller with no visible change.

## October 2 to 3

- First version: press the apple, buy upgrades across 8 stages, celebrate each promotion, and keep your progress saved.
- Special apples, a combo counter that heats up as you tap fast, a help panel, and an apple that spins to show off.
- Animated background scenes for every stage, with birds, trucks, ships, satellites and more.
- Stages 9 to 13 and an ending, with a choice to start again and keep your bonus items.
- Bonus credits, a bonus shop, an autoclicker, boosts (Frenzy doubles every apple for 30 seconds; Golden Hour brings special apples more often) and Extras that open each time you start over.
- Apple Paradise, an optional bonus 14th stage.
- Faces and many costumes for the apple, plus scenery friends: a cat, a dog, a garden gnome, a friendly UFO and a nicer rainbow.
- Light and dark themes, and Full, Lite and Calm effect settings (Lite is chosen automatically on slow machines).
- "Welcome back": helpers keep picking apples for up to 8 hours while the game is closed.
- Fonts are built into the file, so the game works fully offline.
- Fixed: one damaged number in a save no longer throws away all your progress.
