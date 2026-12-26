# Cove — First-Person Coastal VR Beach Experience

A self-contained Three.js (r128) first-person 3D virtual reality beach experience with procedural PBR materials, custom GLSL ocean and sky shaders, spatial stereo Web Audio, and interactive beach & swimming physics.

## Quick Start
- Open `index.html` directly in any modern desktop or mobile browser, or deploy the root files directly to GitHub Pages.
- Tap **Step Onto the Beach** on the poster title page to enable live stereo coastal audio, and tap **?** in the top-right corner anytime for the full controls guide.

## Release Changelog

### v1.0.1 (2026-12-26)
- **App Icon & PWA Manifest**: Added the Painterly Sunset Cove app icon across `favicon.png` (64×64), `apple-touch-icon.png` (180×180), `icon-192.png` (192×192), and `icon-512.png` (512×512), wired into `index.html` and `manifest.json` for iOS/Android Add-to-Home-Screen support.

### v1.0.0 (2026-12-26)
- **Cinematic Poster Title & Zero-Scroll Mobile UI**: Full-bleed poster opening screen with a top-right `?` guide modal and a zero-scroll 4×2 mobile action dock (`Run`, `Sit`, `Kneel`, `Lie`, `Look Down`, `To Ocean`, `Draw`, `Reset`).
- **First-Person Body & Postures**: Seamless skinned legs, feet, rounded heels, natural toes, curved hands, and shadow-only head/neck; two-stage planted-feet sit-down and stand-up animations; three sitting poses (including palm-planted-on-sand with spread fingers and relaxed cross-legged tailor sit); cervical head-look limits when seated; 3D sand drawing eroded by footsteps, wind, and waves.
- **Swimming, Treading Water & Back-Floating (up to 3.0m depth)**: Four-phase human breaststroke above 1.2m depth with dynamic wrist rotation, frog kicks, breath-lift bob, and hand-pull droplets; upright chin-depth treading water (>1.48m) with leg kicks and slow hand sculling; floating flat on your back when lying down in water; shoreward wave drift when motionless.
- **Playful Golden Beach Dog**: Unified 3D skinned canine model with layered wind-ruffled volumetric fur shells, feathered golden plume tail, weighted running with fine directional sand kicks, sitting companion routine, deep-water doggy-paddle swimming following the player up to 3.0m depth, wet-fur shake-off, and world-anchored V-wake ocean ripples.
- **Living Coastal Environment**: Granular multi-mineral sand with 3,600 dynamic 3D micro-sand grains and sunlit quartz glints, solid outward-facing curved palm trees, normal-mapped coastal granite boulders with seaward-only multi-layer wave crashes (3D churning liquid surge wall, opaque waterline splashes, lacy spray sheets, sparkling GPU droplets, and backlit sea mist), scaled-down wave impacts on player and dog, sunset diamond water sparkles, and stereo spatial Web Audio.
