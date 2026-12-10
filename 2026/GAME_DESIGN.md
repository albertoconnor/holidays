# 2026 Holiday Mini-Adventure: "Willow & The Lost Letter"

## 1. Cast of Characters

- **Willow (Main Playable Character)**:
  - Brown and white mackerel tabby (`she/her`), modeled from [`Willow/`](file:///Users/amjoconn/Development/holidays/Willow) reference photos ([IMG_8690.JPG_compressed.JPEG](file:///Users/amjoconn/Development/holidays/Willow/IMG_8690.JPG_compressed.JPEG), [IMG_7136.JPG_compressed.JPEG](file:///Users/amjoconn/Development/holidays/Willow/IMG_7136.JPG_compressed.JPEG)).
  - Markings: warm brown tabby base (`#5c4332` / `#785840`), dark mackerel stripes (`#261b14`), vertical white nose blaze, white whisker pads/muzzle (`#f4ebd9`), white paws, pink nose/blep (`#f29cb6`), and bright green-gold eyes (`#8ce874`).
  - Starts outside in Screen 1 (Front Yard & Driveway) and leads the adventure.
- **Helix (Support Character & Playable Companion)**:
  - Black cat (`she/her`), green-gold eyes (`#6eeb83`), dark charcoal-black coat (`#0d0c12` / `#1f1d2b` firelight sheen).
  - Introduced in **Screen 2 (Back Door)** waiting by the concrete steps watching the squirrel. Once introduced (or toggled via `CAT: WILLOW` / `CAT: HELIX`), players can switch between Willow and Helix at any time.
- **Cheeky Squirrel (Letter Thief)**:
  - Bushy-tailed brown squirrel perched on the overhanging branch of the big V-trunk tree in the front yard.
  - Hops down to snatch the Holiday Letter from the open left-facing mailbox and scampers right down the driveway to the cedar branches above the back door.
- **Neko (In Memoriam Mantel Portrait & 8-Bit Gallery)**:
  - Beloved grey tabby (`she/her`) modeled from [`Neko/`](file:///Users/amjoconn/Development/holidays/Neko) reference photos.
  - **Tribute in the Living Room (Screen 3)**: A half-size (`12×13`) framed pixel miniature with a flickering votive candle on the fireplace mantel (`x: 160, y: 46`). Clicking it plays a 3-note chime and opens `#neko-modal` with 4 hand-crafted cute `80×60` 8-bit pixel-art illustrations of Neko (plus a `MODE: 8-BIT ART` / `MODE: REAL PHOTO` toggle).

---

## 2. Connected Three-Screen Story Flow (Implemented in [`index.html`](file:///Users/amjoconn/Development/holidays/index.html))

### Screen 1: Front Yard, Big Tree, Sideways Mailbox & Driveway
- **Perspective** (modeled after [`IMG_8957.HEIC`](file:///Users/amjoconn/Downloads/download%20(4)/IMG_8957.HEIC)):
  - **Left**: The road receding diagonally toward the horizon behind the **Big V-Trunk Tree** in the snowy front lawn.
  - **Center**: Soft snowy winter horizon haze and the **white mailbox on its dark post** at the foot of the porch steps, facing **left** in profile with its door open and the sealed Holiday Letter sticking out.
  - **Right**: Side-profile **front porch** with 3 side-view concrete steps (`_|`) and diagonal black handrail descending left toward the mailbox, rusticated grey stone masonry with red mortar, two thick square white pillars, dark porch roof, and the main house extending right.
  - **Foreground**: The continuous snowy **driveway** connecting right into Screen 2.
- **Action**: Walking Willow up to the mailbox (or clicking the mailbox/tree) causes the squirrel to leap down from the big tree branch, grab the Holiday Letter, and dash right down the driveway. Walking right along the driveway (or clicking the right arrow) transitions to Screen 2.

### Screen 2: Back Door, Stone Wall, Garage & Helix's Introduction
- **Perspective** (modeled after [`IMG_8958.HEIC`](file:///Users/amjoconn/Downloads/download%20(4)/IMG_8958.HEIC), cleaned of the AC unit and scooters):
  - **Left**: Rusticated grey stone block wall with red-tinted mortar, upper window ledge, and double-pane casement window glowing with indoor firelight.
  - **Center**: Recessed cream-siding back door alcove with dark overhang roof, overhead porch light, 4 snowy concrete steps with the left black iron handrail, and the white back door with its glowing stained/leaded glass window.
  - **Top**: Overhanging snowy cedar branches where the squirrel is perched clutching the stolen letter.
  - **Right**: Wooden fence gap and the angled cream-siding detached garage with its white paneled door.
- **Action**: Helix is waiting by the back steps. Visitors can walk left along the driveway back to Screen 1, inspect the squirrel in the cedar branches, pet Helix and Willow, or click the glowing back door to enter Screen 3 (Cozy Living Room). *(Next iteration: add the back-door team-up puzzle to get the letter back from the squirrel.)*

### Screen 3: The Cozy Living Room (Reward & Sandbox)
- Full interactive living room with the fireplace, 8-bit chiptune turntable, Neko's miniature mantel portrait, stockings (`A` & `R`), tree light modes, wrapped gifts, cocoa tray, toy mouse, and the Holiday Postcard modal.
- Visitors can step back outside anytime via the `<- OUT` doorway marker on the left or the `SCENE: 3/3 INSIDE` button in the top bar.

---

## 3. Skip Button with Playful Friction

- A visible **`SKIP TO CARD`** button stays in the top bar from the very start.
- Clicking it during Screen 1 or Screen 2 triggers a retro confirmation prompt:
  > *"Skip Helix's outdoor adventure and head straight into the living room to read the card?"*
  > `[ KEEP PLAYING ]`  `[ YES, SKIP TO LIVING ROOM & CARD ]`
- Choosing skip transitions straight into Screen 3 (Cozy Living Room) and opens the Holiday Card modal.

---

## 4. Design Notes & Reference Photos Needed

1. **Pacing Across 3 Screens**:
   - **Screen 1 (Front of House)** should be a crisp 10–15 second interactive intro (click mailbox/snowbank -> wind blows letter right -> walk Helix right to follow it).
   - **Screen 2 (Back Door)** carries the main mini-puzzle (20–30 seconds).
   - **Screen 3 (Living Room)** is the warm payoff and sandbox.
2. **Mobile Tap Ergonomics**:
   - Since many people will scan the QR code from the physical postcard on their phones, all outdoor hitboxes should be generous (`>= 28x28` virtual pixels) and work with single taps.
3. **Reference Photos Status**:
   - **Willow** ([`Willow/`](file:///Users/amjoconn/Development/holidays/Willow)): Added and integrated as a playable cat in [`index.html`](file:///Users/amjoconn/Development/holidays/index.html).
   - **Neko** ([`Neko/`](file:///Users/amjoconn/Development/holidays/Neko)): Added and integrated into the fireplace mantel 8-bit portrait and 4-photo 8-bit tribute viewer in [`index.html`](file:///Users/amjoconn/Development/holidays/index.html).
   - **Front of the house / mailbox** and **back door**: Still to be gathered later when ready to build Screen 1 and Screen 2.
