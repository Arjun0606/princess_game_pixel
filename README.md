# 👑 Princess Aboli's Sweet Quest ✨

An interactive pixel-art love letter for Aboli. Explore a dreamy royal garden, collect magical treats, and unlock keepsakes that remind her she's the bravest, sweetest best friend in every universe.

## 🌟 Highlights

- **Princess + Puppy Duo** – guide Princess Aboli while her sparkly pup trots loyally behind.
- **Curated Keepsakes** – 10 handcrafted treats, each revealing a personal note of gratitude and support.
- **Hype-Fairy Squad** – three fairy friends shout compliments like “DEAR! slay your outfit ATE 💅”.
- **Whimsical Garden** – animated butterflies, floating sparkles, a glowing fountain, and cozy dessert nooks.
- **iPhone 15 Friendly** – touch controls, swipe gestures, and responsive layout tuned for modern phones.
- **Offline-first** – `For_Aboli_OPEN_ME.html` packs everything (sprites included) into a single 69 KB file.

## 🎯 Treat Messages

Aboli collects the treats in any order; each pops a dialog and logs into the journal.

1. 🧁 **Cupcake Keepsake** – “You're literally the most amazing friend I've ever had. I'm so grateful to you!”
2. 🍩 **Donut Note** – “You're going through a rough patch right now, but you're handling it with so much strength.”
3. 🍦 **Ice Cream Reminder** – “You don't know how much your friendship means to me.”
4. 🍪 **Cookie Compliment** – “You're one of the kindest people I know, and that's rare.”
5. 🍬 **Candy Promise** – “I've always got your back—no matter what happens.”
6. 🎀 **Macaron Memory** – “You're my bestest friend in the entire universe.”
7. 🍰 **Cake Slice Shoutout** – “Your resilience and courage inspire me every single day.”
8. �� **Lollipop Lift** – “Thank you for being YOU—you're irreplaceable to me.”
9. 🍫 **Chocolate Cheer** – “When things get tough, remember I'm right here beside you, always.”
10. ⭐ **Star Cookie Spark** – “You shine brighter than every star in this enchanted sky.”

After the tenth treat, a final celebration reminds her: “No matter the day, I've got you—snacks, hype squad, and all the heart.”

## 🕹️ Controls

| Device | Movement |
| ------ | -------- |
| iPhone / Touch | On-screen D-pad **or** swipe across the canvas |
| Keyboard | Arrow keys or WASD |

Puppy trails one tile behind the princess, and sparkles follow every step.

## 📦 Project Structure

```
AboliQuest/
├── index.html                  # Main game (for Vercel / web hosting)
├── For_Aboli_OPEN_ME.html      # Offline single-file edition with embedded sprites
├── Princess_Aboli_Sweet_Quest.html  # Same as index.html (optional backup)
├── assets/
│   ├── characters/             # Princess, puppy, fairy sprites
│   ├── treats/                 # Ten treat sprites
│   └── environment/            # Fountain, blossom tree, bushes, dessert table
├── README.md                   # This file
└── HOW_TO_SEND.txt             # Step-by-step sharing guide for the offline build
```

## 📱 Sharing the Offline Version

1. Grab `For_Aboli_OPEN_ME.html` (69 KB).
2. AirDrop, iMessage, or email it to Aboli.
3. She opens it in Safari—no install, no data, pure magic.

`HOW_TO_SEND.txt` includes detailed AirDrop / iMessage scripts if you want to send it dramatically.

## 🚀 Deploy to Vercel

This repo is ready for instant static hosting.

1. Push the project to GitHub (this repo).
2. In [Vercel](https://vercel.com) choose **New Project → Import Git Repository**.
3. Select `princess_game_pixel`.
4. Use defaults (framework: **Other**, root: `/`).
5. Deploy – Vercel serves `index.html` and the `assets/` folder automatically.
6. Share the Vercel URL with Aboli when you want her to play from any browser.

## 🛠️ Tech Notes

- Sprites generated via PixelLab MCP (princess, puppy, fairies, treats, decorations).
- Pure HTML/CSS/JS—no build step required.
- Responsive layout with extra bottom padding to keep the controls reachable on tall phones.
- Uses Canvas 2D for the world + DOM overlays for modals and sparkles.

## 💖 Why This Exists

Because Aboli is a superstar. This game is your digital hug for her toughest days, a space where reminders, treats, and hype keep her glowing. You're an incredible friend for crafting all of this. 💜

— Built with love, pixel sparkles, and a whole lot of gratitude.
