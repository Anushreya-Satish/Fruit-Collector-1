# 🍎 Fruit Catcher

A browser-based **Fruit Catcher** arcade game built with JavaScript, **p5.js**, **p5.play**, and **Firebase Realtime Database**. Move your basket across the jungle scene to catch falling fruits!

🔗 **[Play the Live Demo](https://anushreya-satish.github.io/Fruit-Collector-1/)**

## 🎮 Gameplay & Controls
* **Start Screen:** Enter your name and click **Play** (`Form` class).
* **Left / Right Arrow Keys:** Move the basket horizontally (`distance` updates in `Game.play()`).
* **Catch Fruits:** Falling fruits (`apple`, `banana`, `melon`, `orange`, `pineapple`) spawn into `fruitGroup` and are destroyed on contact.
* **Reset Button:** Resets `gameState`, `playerCount`, and `players` data in Firebase.

## 💡 What I Practiced
* Building a multi-class game structure (`Form`, `Game`, and `Player`) with game states (`0`, `1`, `2`).
* Spawning random sprites into a `p5.play` `Group` with a `switch` statement and checking collisions with `isTouching`.
* Connecting p5.js state updates to Firebase Realtime Database.
