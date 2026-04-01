# Aura
AURA — Your Body, Visualized  A real-time webcam particle art experience powered by AI hand tracking. Move your hand and watch it respond.
🎬 What It Does
AURA uses your webcam and Google's MediaPipe Hands AI to detect your hands in real time. Every movement of your hand paints living particle art directly onto the screen — aurora trails, ink bleeds, fire, glitch, shattered glass, and constellations. Stop moving and the particles fade. Move fast and the screen explodes.

✋ How to Use

Click ALLOW CAMERA and grant webcam permission
Raise your open hand into the lower half of the frame
Move your hand — particles trail your every movement
Lower your hand to stop

KeyAction1 – 6Switch between the 6 visual modesSpaceCapture and download a screenshotFToggle fullscreenSensitivity sliderControl how reactive the particles are

🎨 6 Visual Modes
#ModeEffect  1 AURORAFlowing rainbow sine-wave trails
2 INKDark bleeding blobs with gravity
3 GLITCHRGB chromatic aberration + static bursts
4 FIRERising flame particles that cool to smoke
5 SHATTERGlass shard physics that bounce and crumble
6 CONSTELLATIONStar trails that connect into glowing networks

⚙️ Tech

Single HTML file — no install, no build tools, no npm
MediaPipe Hands — Google's ML hand landmark detection (21 points per hand)
Canvas 2D — 60fps particle rendering with trail history
Web Audio API — generative drone that reacts to motion intensity
Google Fonts CDN — Bebas Neue + JetBrains Mono 
live demo : https://innervisual.netlify.app
