Architecture & Requirements Checklist
✅ Abstract Class + Inheritance
GameObject  (abstract)
├── Shuttlecock   — circular cork with motion trail, gravity, bounce
└── Paddle        — rounded rectangle racket for player & AI
GameObject defines: x, y, velX, velY, width, height, color, abstract move(), abstract draw(), concrete getBounds(), triggerGlow().
✅ Collision Detection (2 moving shapes)

Shuttle ↔ Player Paddle → glow flash, particle burst, velocity redirect
Shuttle ↔ AI Paddle → same effects + AI-direction bounce
Shuttle ↔ Net → horizontal bounce with white particle spray
All detected via Rectangle.intersects() on getBounds()

✅ Buttons + Mouse Events

⏸ PAUSE button — toggles game pause state
↺ RESTART button — resets scores and spawns new objects
LOGIN / REGISTER buttons on the auth screen
Keyboard: W/S or ↑/↓ to move paddle; P to pause; R to restart; Enter to continue after a round

✅ GUI Design

Dark neon court with animated grid on auth screen
Glowing shuttlecock with feather skirt, motion trail, shine dot
Gradient paddles with label and shine stripe
Particle explosion on hit/score
Floating score announcements ("YOUR POINT!", "Rally x5")
Post-round overlay with leaderboard

✅ File I/O — Login & Register

users.txt — stores username:hashedPassword pairs
scores.txt — stores username:bestScore pairs
Register: validates 3+ char username, 4+ char password, blocks duplicates
Login: verifies hashed credentials
Best score saved per session; leaderboard shows top 5


Controls
KeyActionW / ↑Move paddle upS / ↓Move paddle downPPause / ResumeRRestart gameEnterContinue after a round

File Overview
FileRoleGameObject.javaAbstract base class for all game objectsShuttlecock.javaCircular object — cork, feathers, trail, gravityPaddle.javaRectangular object — player & AI racketTrail.javaMotion trail helperParticle.javaVisual burst particles on collisionScoreManager.javaFile I/O for users and high scoresAuthPanel.javaLogin / Register animated screenGamePanel.javaGame loop, rendering, AI, collision, HUDBadmintonGame.javamain() entry — JFrame + CardLayout routing
