# Changelog

Zeekret Dash for the Zeekr 7X head unit. Download the latest from **[zeekret.pages.dev](https://zeekret.pages.dev/)** on the car's screen.

## Zeekret Dash 1.36 beta 8 (pre-release)
- **Side view at low speed: no more fisheye.** The picture is now straightened like the blindspot view, looking straight
  out from the side of the car.
- **New: Zoom for the side view** (70–300 %), next to Height: Blindspot ▸ Camera ▸ Safety ▸ Adjust side view. Not yet
  tried in a car: check the picture once before you rely on it.
- Everything from 1.36 beta 7.

## Zeekret Dash 1.36 beta 7 (pre-release)
- **New: Side view at low speed** (Blindspot ▸ Camera ▸ Safety, off by default). Below 25 km/h the side camera shows the
  view beside the car (motorbikes, kerb) instead of the blindspot view, and goes back above 28 km/h. Works on the head
  unit and the HUD; the mirror keeps its own view. **Adjust side view height** opens Aim, where you set how high it looks.
  Not yet tried in a car: check the picture once while parked or driving slowly before you rely on it.
- Everything from 1.36 beta 6.

## Zeekret Dash 1.36 beta 6 (pre-release)
- **New: 2nd row AC On / Off**, on the Car page and as an Automation action (for example: car switched on → 2nd row AC
  off). Try it once while parked: Dash checks 5 seconds later what the car really did. On the Car page it tells you if
  the car didn't keep it, and the fault log notes it for automations too.
- Everything from 1.36 beta 5.

## Zeekret Dash 1.36 beta 5 (pre-release)
- **Hidden errors now show in the fault log.** When a part of Dash failed (camera, mirror, recorder, navigation,
  automations, car readings) and the app carried on, nothing was written. Now the first error of each kind is noted,
  without any places, links or codes. Nothing else changed.
- Everything from 1.36 beta 4.

## Zeekret Dash 1.36 beta 4 (pre-release)
- **Fix: the turn signal opens the blindspot camera again** (broken in 1.36 betas 2 and 3). When Dash started, the
  turn-signal reader could ask for the car while another part was still connecting, get no answer and never try again.
  Now the car connection is set up by one part at a time and tried again every 5 seconds if it fails.
- Everything from 1.36 beta 3.

## Zeekret Dash 1.36 beta 3 (pre-release)
- **Known problem:** on 1.36 beta 2 the turn signal stopped opening the blindspot camera on one car (the steering-turn
  camera still worked; 1.35 works). The cause isn't found yet, so this beta may have it too. If you rely on the turn-signal
  camera, stay on the release (1.35).
- The fault log now writes a "Turn signals: ..." line each time the car's turn-signal readings change, to find the cause.
- Everything from 1.36 beta 2.

## Zeekret Dash 1.36 beta 2 (pre-release)
- **Regenerative braking** levels are now named **Off / Low / Standard / Strong** (Standard and High in the car's menu
  on firmware 2.1.1).
- A few seconds after you tap a level, Dash checks what the car really kept and tells you if it's another one. On
  firmware 2.1.1 the car keeps Low, but **Off goes back to Standard**.
- **At start-up** stops after two tries when the car doesn't keep the level, instead of trying for up to 90 seconds.
- Everything from 1.36 beta 1.

## Zeekret Dash 1.36 beta 1 (pre-release)
- **Regenerative braking** on the Car page: Off / Low / Medium / High, how strongly the car slows down when you lift
  off. Also an automation action. **Not tested on a car yet:** try it parked first and check the car's own menu.
- **At start-up** (off until you pick a level): sets your level each time the car is switched on, only while it stands
  still, and checks that the car kept it. You can still change it during the drive.
- **Search car signals** is back under Find a car setting (Car page, read-only).
- Everything from 1.35.

## Zeekret Dash 1.35 (release)
The 1.34 betas, now the release:
- **Night dim for the whole screen** when the car reports night, over every app; off in R so the reversing camera
  stays bright. **☾ Night dim card** on Home and the floating panel: tap = on / off, hold for a 10-80 % slider.
- **Battery at arrival learns by itself** from your own driving, town and highway apart, and corrects itself during
  every trip, whichever phone app sends the route.
- **Send battery % to my Android box** (off until you switch it on), for Zeekret+ on an Android box in the car.

## Zeekret Dash 1.34 beta 4 (pre-release)
- **Send battery % to my Android box** (Battery at arrival page, off until you switch it on): for Zeekret+ on an
  Android box in the car, so Google Maps there can plan with the car's real battery. Sent encrypted, about once a
  minute; needs Battery at arrival on and internet in the car.
- Everything from 1.34 beta 3.

## Zeekret Dash 1.34 beta 3 (pre-release)
- **Battery at arrival is always worked out by Zeekret Dash** from what it learned from your own driving (town and
  highway apart), whichever phone app sends the route, and it corrects itself during every trip. Until it has
  learned enough, it uses the figure the phone sends.
- Everything from 1.34 beta 2.

## Zeekret Dash 1.34 beta 2 (pre-release)
- **Battery at arrival learns by itself:** Zeekret Dash measures every 1 % of battery against the km you drove in town
  and on the highway, and learns a town figure and a highway figure from your own driving (the last ~300 km count
  most). A route gets the right mix of the two from its average speed, and during the trip the battery really used
  corrects the rest of the estimate (at most ±15 %). Until it has learned enough, it uses the car's own range.
- Everything from 1.34 beta 1.

## Zeekret Dash 1.34 beta 1 (pre-release)
- **Night dim for the whole screen:** when the car reports night, the whole head-unit screen darkens, over every
  app (Google Maps too). Touches still work. It comes off in R so the reversing camera stays bright, and the
  blindspot pictures, mirror and buttons stay bright above it. Off until you switch it on.
- **☾ Night dim card** on Home and the floating panel, in the Automation card's place (Automation is in the side
  menu). Tap = on / off. **Hold** for a darkness slider, 10-80 % in 10 % steps, shown on the screen as you slide.
  Also under Blindspot ▸ Screen dim, and as an automation action.
- **Home rows 1-2:** Blindspot camera, Show it on, Car's blindspot lamp; then Rearview mirror, Mirror view,
  Low-speed emergency braking.

## Zeekret Dash 1.34 (release)
The 1.33 betas, now the release:
- **Charge-to % at a planned charging stop**, worked out on the car, with a choice of reserve (10, 20 or 30 %), and a
  **warning when you'd arrive under your reserve**.
- **Charging countdown** at a charger ("⚡62% · 14 min"); the ⚡ figure shows only while charging.
- **HUD like Google on the head unit:** metres under 1 km, read every 2 s while navigating; old figures are marked.
- **HUD traffic bar** under the battery lines when your route comes with traffic data. No next turn on the HUD.
- **Low-speed emergency braking** and **Rear fog light** cards; On shows in red.
- Nearby Charger closes after charging; battery at arrival turns red at 5 % or less.

## Zeekret Dash 1.33 beta 13 (pre-release)
- **HUD traffic bar fixed:** it now shows whenever your route comes with traffic data, also while Zeekret+ sends
  the route.

## Zeekret Dash 1.33 beta 12 (pre-release)
- **No next turn on the HUD any more:** it is clear on the main screen.
- **HUD traffic bar is back** at its old place under the battery lines, when your route comes with traffic data.
- **Low-speed emergency braking** and **Rear fog light** cards show On in red, like the other cards (Home and the
  floating panel).

## Zeekret Dash 1.33 beta 11 (pre-release)
- **Next turn, simpler:** no road name on the HUD. The arrow and the distance are always shown (the distance back
  at the larger size, "0 m" at the turn until the next one), with the lanes beside them at junctions.

## Zeekret Dash 1.33 beta 10 (pre-release)
- **Next turn on one line:** the HUD's next turn now fits in the middle between the two blindspot camera pictures,
  never touching them: the arrow, the distance (same size as the HUD's second line), then the lanes, or the road
  name when there are no lanes.

## Zeekret Dash 1.33 beta 9 (pre-release)
- **Next turn on the HUD:** while Google Maps navigates over Android Auto (with Zeekret+ beta 14 on the phone), the
  HUD shows Google's next turn near its lower edge: a turn arrow, the distance counting down, the road name and,
  at bigger junctions, the lanes (the ones to use bright). Roundabouts show the exit number. HUD only.

## Zeekret Dash 1.33 beta 8 (pre-release)
- **Nearby Charger closes after charging:** a charger panel that came up by itself on low battery now closes once
  the battery has charged 10 % or more, and no longer comes back after the next 10 km. A panel you open with the
  Charger button stays until you close it.

## Zeekret Dash 1.33 beta 7 (pre-release)
- **Warning when you'd arrive under your reserve:** on a live Google Maps route with no charging stop planned, if
  the arrival % stays under your "Arrive with at least" setting, the HUD shows "⚠ Under 30% at arrival" once per
  route and the Nearby Charger panel comes up (when charger search is on for your car).
- **Charging countdown:** at a charger the HUD shows how long until the charge-to %, e.g. "⚡62% · 14 min", taken
  from how fast the battery is really rising; "⚡62% ✓" when you can go.
- **HUD keeps up faster:** the live route is read every 2 s while navigating (was 5 s).
- The "Map link" menu is now "Battery at arrival". Old test tools on the Car page and the unused traffic bar are
  gone. New installs show the battery panel on the HUD only (change it in Battery at arrival ▸ Where it shows).

## Zeekret Dash 1.33 beta 6 (pre-release)
- **Low-speed emergency braking on Home:** a card on Home and on the floating panel shows whether it is on and
  switches it with one tap (hold opens the Car page). It takes the place of Night dimming, which is still in the
  Display settings.

## Zeekret Dash 1.33 beta 5 (pre-release)
- **Distance on the HUD like Google on the head unit:** under 1 km it now shows metres (500 m, 480 m, 460 m … in
  20 m steps), and under 100 m in 10 m steps (90 m, 80 m …). From 1 km up it stays in km.

## Zeekret Dash 1.33 beta 4 (pre-release)
- **Charge-to % only when it matters:** the HUD's ⚡ figure now shows only while the car is charging (in P with the
  battery % going up) or when a charging stop is planned next. Before a trip that needs no charge it no longer
  appears, even if you would arrive a little under your reserve.

## Zeekret Dash 1.33 beta 3 (pre-release)
- **Choose the charge reserve:** Battery at arrival ▸ Charge to ▸ "Arrive with at least" 10 %, 20 % or 30 %
  (default 30 %). The HUD's charge-to % plans for reaching the next stop with that much left.

## Zeekret Dash 1.33 beta 2 (pre-release)
- **Charge-to % at a charging stop, worked out on the car:** Google Maps only tells the car the distance to the next
  stop. Once you are at a charging stop and Google moves on to the next leg, the HUD's top line shows how far to charge
  to reach the next stop with 10 % left (🏁 2 h 40 m · ⚡64%). The figure stays put while you charge and goes away
  once you have enough.

## Zeekret Dash 1.33 beta 1 (pre-release)
- **Charge-to % at a planned charging stop:** when Google Maps plans a charging stop next and the phone sends it,
  the HUD's top line adds how far to charge there to reach the stop after it with 10 % left (🏁 20 min · ⚡55%).
- **Battery at arrival turns red at 5 % or less** (was only at 0 %); orange stays 6–20 %.
- **Old figures are marked:** when no new route update has come from the phone for 30 s (no signal, tunnel), the
  km show "≈" until updates come in again.

## Zeekret Dash 1.32 (release)
- **The HUD keeps up with Google Maps:** the live route is fetched every 5 s while driving (was 15 s), and between
  updates the km left count down every second from the car's own speed, so the HUD and the head unit read alike.

## Zeekret Dash 1.31 (release)
- **HUD battery panel in any gear while Google Maps navigates** (P included); without navigation it still hides in P.
- The battery icon after the % on the HUD is 15 % smaller.

## Zeekret Dash 1.30 (release)
- **HUD battery panel:** line 1 = 🏁 time left (e.g. 🏁 20 min), line 2 = km left · arrival time · battery %
  with the battery icon after it (12 km · 19:59 · 68%🔋); the battery part still turns orange / red when low.

## Zeekret Dash 1.29 (release)
- **HUD battery panel in Google Maps' order:** line 1 = time left, line 2 = km left · 🏁 arrival time · battery %
  (the battery part still turns orange / red when low), so the HUD and the head unit read alike.
- **Battery at arrival:** uses the consumption and the battery size the phone sends with the live Google Maps route;
  the Battery size setting is gone from the Map link page.
- **Charger button** above the floating panel button (fast chargers nearby at any battery level); a charger card that
  opened by itself comes back after another 10 km; the blindspot lamp opens that side's camera from **30 km/h**.

## Zeekret Dash 1.28 betas (pre-release)
- **1.28.beta3:** **battery at arrival** takes the car's battery size from the phone, so the Map link page no longer
  has a Battery size setting (it shows the size in use).
- **1.28.beta2:** **battery at arrival** uses the consumption the phone sends with the live Google Maps route (when the
  phone sends one), so the car's % matches the phone's plan more closely. Texts on the Map link page now name only the
  Zeekret phone app.
- **1.28.beta1:** a **Charger button** (lightning bolt) above the floating panel button: tap it for the fast chargers
  nearby at any battery level (needs Nearby Charger for the car). A charger card opened with the button closes for good
  on ✕; one that opened by itself (battery at 30 %) comes back after another 10 km. The car's **blindspot lamp** now
  opens that side's camera from **30 km/h** (was 60). Keep your eyes on the road: let a passenger use it, or stop first.

## Zeekret Dash 1.28 (release)
- **Floating panel for while driving:** in D, the round button (where the mirror button was) opens the Home cards
  over most of the screen, a little in from the edges, with big text in 3 columns; a tap does what the Home card does.
  It closes 10 s after the last touch, on a touch outside, or with its button. The button's three lines are now
  equal and centred. The rearview mirror and Trailer buttons are off for now (Trailer mode is a card in the panel).
  Keep your eyes on the road: let a passenger use the panel, or stop first.
- **HUD battery panel:** top line = arrival time (🏁 07:24); below it time left · km left · battery at arrival,
  only the battery part orange or red when low. Time left follows Google Maps more closely.
- **Update notice:** Home shows a card when a newer version is out on zeekret.pages.dev (Download / Later).

## Zeekret Dash 1.27 betas (pre-release)
- **1.27.beta10:** **update notice.** Zeekret Dash now checks zeekret.pages.dev every few hours while its pages are
  open; when a newer version is out, Home shows a card with **Download** and **Later**. Cars on a beta are told about new
  betas and releases, cars on a release only about releases. Earlier versions can't do this: install this one once by hand.
- **1.27.beta9:** the HUD's **time left** now counts to the middle of Google's arrival minute ("Arrive 20:05" can mean
  20:05:00-20:05:59), so it no longer reads a minute under Google Maps / Android Auto about half the time. A new
  arrival time from the phone now reaches the car at once instead of up to 15 s later.
- **1.27.beta8:** on the HUD, the battery panel's **top line shows only the arrival time** (🏁 07:24); the line below
  reads **time left · km left · battery at arrival** (18 min · 23.4 km · 🔋 76%), with only the battery part in orange
  or red when it is low. The floating panel sits **7 % in from the top and bottom** (left 3 %, right edge 89 %).
  Keep your eyes on the road: let a passenger use the panel, or stop first.
- **1.27.beta7:** the floating panel sits **3 % in from the left, top and bottom** edges; its right edge stays at
  89 % of the screen. Its text is a little smaller (90 % of beta 6). Keep your eyes on the road: let a passenger use
  the panel, or stop first.
- **1.27.beta6:** the floating panel shows **only the Home cards** (no menu), over the **left 89 % of the screen**, full
  height, big text, 3 columns. The **rearview mirror button is gone for now**; the panel's button takes its spot.
  Keep your eyes on the road: let a passenger use the panel, or stop first.
- **1.27.beta5:** the floating panel covers the **left 87 % of the screen**, full height, and **all its text is twice as
  big** on every page and card; its Home page still shows 3 columns × 5 rows. Keep your eyes on the road: let a
  passenger use the panel, or stop first.
- **1.27.beta4:** the floating panel covers the **left 90 % of the screen**, full height, and its Home page shows the
  cards in **3 columns** (5 rows), like the app's own screen. The **Trailer button is gone for now**; the panel's button
  takes its spot, and Trailer mode is on the panel's Home page. Keep your eyes on the road: let a passenger use the
  panel, or stop first.
- **1.27.beta3:** the floating panel is wider: it now covers the **left 80 % of the screen** (was half), full height,
  5 % see-through, with every page of the app. Keep your eyes on the road: let a passenger use the panel, or stop first.
- **1.27.beta2:** the floating panel now shows **every page of the app** over the left half of the screen, full height,
  5 % see-through. Clip playback and the Aim live preview stay P-only; typing and permission questions need the app's
  own screen, parked. A second tap on its button closes it, and it makes way for a blindspot picture. A tap on a car
  control card on Home reads the car first. Keep your eyes on the road: let a passenger use the panel, or stop first.
- **1.27.beta1:** a floating **control panel**. In D, a third round button above the Trailer button opens the Home cards
  over the screen; a tap does what the Home card does. Car controls send nothing until the car has reported its value.
  The panel closes 10 s after the last touch, on a touch outside, or on ✕. The app's notification now opens the app,
  and the Aim live preview works only in P. Keep your eyes on the road: let a passenger use the panel, or stop first.

## Zeekret Dash 1.27
- Stability update.

## Zeekret Dash 1.26 betas (pre-release)
- **1.26.beta12:** the head-unit blindspot panel is always Medium (Size option removed); drag to move it, pinch to resize
  it (shape kept); place and size are remembered and logged (Display ▸ Reset panel place and size). The rearview
  mirror's saved spot is logged when it opens.
- **1.26.beta11:** the Trailer button while on: dark, thick amber ring, amber trailer (beta 10 was white); the trailer
  drawing sits 2 px further left inside its circle.
- **1.26.beta10:** the Trailer button while Trailer mode is on: white with a dark trailer and an amber ring (was green).
- **1.26.beta9:** floating **Trailer** button right above the mirror button (same size, 5 mm gap): tap = Trailer mode
  on / off like the Home card; green while on.
- **1.26.beta8:** the HUD traffic bar is 10 px thick (12 px in beta 6–7), the white car dot 22 px (was 18) and the 🏁
  destination flag 25 px (was 28).
- **1.26.beta7:** the HUD 🏁 destination flag is 28 px (35 px in beta 6).
- **1.26.beta6:** the HUD traffic bar is 1.5x thicker, the 🏁 destination flag 2.5x bigger, and the bar sits 20 px
  lower.
- **1.26.beta5:** the HUD traffic bar moved up another 20 px, to 165 px above the HUD's lower edge.
- **1.26.beta4:** the HUD traffic bar moved up another 25 px, to 145 px above the HUD's lower edge (at 120 px it sat
  right at the edge of the visible area).
- **1.26.beta3:** the HUD traffic bar moved up to 120 px above the HUD's lower edge (at 25 px it was out of view).
- **1.26.beta2:** the HUD traffic bar sits on its own near the bottom of the HUD (25 px above its lower edge); the
  arrival time and battery lines stay at the top.
- **1.26.beta1:** the HUD traffic bar shows about the **next 15 minutes** of driving (10–30 km, from Google Maps'
  own average speed for the rest of the route): about 10 km in town, up to 30 km on the highway. A short jam is always
  at least 3 px wide, so it never disappears. Near the destination the bar ends at the destination with a 🏁 flag.

## Zeekret Dash 1.26
- Everything from 1.25 beta 1: HUD **traffic bar of the next 50 km**, only the battery %
  coloured, time left **1 h 25 m**.
- Head-unit battery panel: default spot **0.5 cm lower** (every car moves to it once; Reset goes there).

## Zeekret Dash 1.25 betas
- **1.25.beta1:** HUD battery panel line 3 = a small coloured **traffic bar of the next 50 km** (blue clear, orange slow,
  red jam; white dot = your car), from Google Maps' traffic on the phone. Only the battery
  % turns orange / red when low. Time left over an hour reads **1 h 25 m**.

## Zeekret Dash 1.25
- **Link by QR:** Map link (side menu) shows the pair code as a QR. The Zeekret phone app (.64)
  links to the car by scanning it (**Scan car code**), no typing. **New code** breaks every link at once.
- Everything from the 1.24 betas below: HUD time left, and the car licence + Renew on the linked Zeekret phone app.

## Zeekret Dash 1.24 betas (pre-release)
- **1.24.beta1:** HUD battery panel line 1 shows the time left next to the arrival time: **🏁 08:25 · 18 min**
  (**1 h 25** over an hour). Only with a live Google Maps route.
- **1.24.beta2:** the car can be linked to the Zeekret phone app (type the car's pair code in Zeekret ▸ Settings ▸
  Zeekret Dash; Zeekret .63 or newer). The phone then shows this car's licence with a **Renew** button. Only a one-way
  hash of the pair code is sent, never the code itself.

## Zeekret Dash 1.24
- **Lane keep assist** On / Off: new car control on the Car page and as an Automation action ("Then").
- HUD battery panel: **arrival time on top** (🏁 08:25), battery % and km below (🔋 43% · 12 km), 5 mm higher.
- New defaults (fresh install and the Reset buttons; your saved settings stay): mirror view **Slide-in**; Slide-in side
  zoom 110 %, side height 6°; Blindspot mirror zoom 67 %, inner ↔ outer 0°; Aim (left / right) swing 45°, lift 11°,
  view width 135 %.
- Includes the 1.23 betas: battery panel on the head unit further left and 6 % bigger.

## Zeekret Dash 1.23 betas (1.23.beta1 – beta5)
- Battery at arrival panel on the head unit: default spot about 9.4 cm further left than 1.23 (same height), text and
  icons 6 % bigger. Every car moves to the new spot and size once after updating; Reset goes there from then on.

## Zeekret Dash 1.23
- Battery at arrival panel on the head unit: **one fixed default spot** (lower right, just left of the mirror button).
  Moving or resizing the rearview mirror no longer moves it, and **Reset** always puts it back there. A spot you
  dragged it to yourself stays until you tap Reset.
- Battery at arrival icon follows the shown %: 🔋 21–100 %, 🪫 orange 1–20 %, 🪫 red with a red glow at 0 %
  (head unit and HUD).

## Zeekret Dash 1.22 betas (1.22.beta12 – beta30)
- New **Nearby Charger** card: suggests the 3 nearest fast chargers (120 kW+) when the car is switched on below 30 %
  and when the battery drops to 30 %. Needs charger search switched on in the licence (greyed out, "Licence required",
  otherwise). The suggestions card stays until ✕, updates distances while driving and searches again after 10 km.
- Automation: battery triggers (**battery rises / drops to %**), battery condition (**above / below %**) and a
  **Suggest chargers** action.
- **Trailer mode** also switches the mirror to Blindspot; Off puts back the view you had.
- Home: row 4 Acceleration mode · Steering · Damping, row 5 Nearby Charger · Battery at arrival · Rear fog light.
  Licence and About moved to the side menu only.
- Battery at arrival on the HUD: two centred lines, **🔋 76% 🏁** and **23.4 km · 07:24**, no background, placed
  higher; stays up while driving (also over a blindspot picture). Default **Show on: Both**.
- The licence refreshes when you open the app (at most once a minute).

## Zeekret Dash 1.22 betas (1.22.beta1 – beta11)
- Side menu: new **Map link** item (the Battery at arrival settings) between Car and Automation.
- Battery at arrival panel: placed just left of the mirror button by default, no background; % text bigger, icons smaller.
- Tried and removed: showing the panel only while Android Auto is on screen (the head unit doesn't allow it).

## Zeekret Dash 1.22
- Battery at arrival panel without a background (just the icon and the number).
- New defaults: mirror view **Blindspot**; Aim (left / right) horizon 26°, swing 46°, lift 6°, view width 130 %.

## Zeekret Dash 1.21
- New app icon. Battery at arrival panel: new default place, size and look.

## Zeekret Dash 1.20
- Battery at arrival panel is one short line: **🔋 69% 🏁** (🏠 for home, red 0 % when you won't make it). Twice as
  big, hidden in P.

## Zeekret Dash 1.19
- Battery at arrival **live from Google Maps**: exact km left and arrival time,
  follows every destination change. **Home** and **saved places** (the last 10 shared). Clear destination.

## Zeekret Dash 1.18
- Battery at arrival from a **place shared from Google Maps** on the phone (Share ▸ Zeekret ▸ Battery at arrival). The
  destination is end-to-end encrypted. Asks for location.

## Zeekret Dash 1.17
- New **Battery at arrival** card and page: the battery % you'll arrive with, on the head unit and / or the HUD. Drag to
  move, pinch to resize. Orange below 20 %, red below 5 %.

## Zeekret Dash 1.16
- Home: on cars without adjustable damping (not the Performance trim) the Damping card stays in its place, greyed out
  and marked "Not available"; tapping it only explains why.

## Zeekret Dash 1.15
- Home order: row 3 Dash cam, Automation, Trailer mode; row 4 Acceleration mode, Steering, Damping.

## Zeekret Dash 1.14
- New **Trailer mode** card: On switches low-speed emergency braking off now, at every car start and at 10 km/h;
  Off stops those rules.
- Car page: **Low-speed emergency braking** On / Off.
- Smoother HUD drawing is always on. HUD picture size and height are fixed to fit the visible HUD area.
- New defaults: mirror view Slide-in; Blindspot mirror height and inner / outer 10°.

## Zeekret Dash 1.13
- Smoother HUD: pictures are drawn straight onto the HUD. HUD picture height setting.

## Zeekret Dash 1.12
- HUD picture size setting. Head-unit mirror: drag and pinch any time, the shape never changes, Reset button for 5 s.

## Zeekret Dash 1.11
- USB folder renamed ZeekretDash, backups in ZeekretDash/Backup. No freeze when the HUD picture hides.

## Zeekret Dash 1.10
- HUD border kept inside the visible area. More detail in the fault log.

## Zeekret Dash 1.09
- Damping shows only on cars that have adjustable damping (Performance trim).

## Zeekret Dash 1.08
- Car page ▸ Find a car setting: **Search car signals** by any words (read-only).

## Zeekret Dash 1.07
- **Settings backup / restore** on the USB stick (all settings and automation rules).

## Zeekret Dash 1.06
- **Damping** works (Comfort / Standard / Sport). Automation: Only if gear in P / D / R.

## Zeekret Dash 1.05
- Steering Comfort / Standard match the car. Drive mode renamed Acceleration mode.
- Automation: outside temperature triggers and conditions; speed 0–200 km/h in 5 km/h steps.
- No short HUD / mirror freeze when the camera restarts.

## Zeekret Dash 1.04
- Car controls match the car's Custom drive mode. Home: Damping and Acceleration cards.

## Zeekret Dash 1.03
- Car page: list suspension and drive-mode signals (read-only).

## Zeekret Dash 1.02
- New app icon. Car page ▸ **Find a car setting**: snapshot, change a setting in the car's menu, compare.

## Zeekret Dash 1.01
- Fixes: the app no longer closes when changing tabs after Aim; the Car page no longer redraws in a loop.

## Zeekret Dash 1.00
- First **Zeekret Dash** release. New **Home** screen of cards; Blindspot is one section (Camera / Display / Aim).
- **Car page:** drive mode, steering, sunroof shade, rear fog light, AC, temperature zones, tailgate height.
- **Automation:** "When … only if … do …" rules.
