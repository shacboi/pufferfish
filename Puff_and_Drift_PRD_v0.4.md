# Puff & Drift

**Product requirements document — original v0.1 specification, with v0.4 update**

## Product requirements document

A little fish. A whole ocean to discover.

*Character concept artwork: see original PRD or accompanying media bundle.*

Character concept artwork • not a screenshot or production 3D asset.

## Product vision

A relaxing, child-friendly 3D aquarium sandbox where players become Puffy, a cheerful pufferfish, and freely explore a living marine habitat inspired by Singapore Oceanarium. Curiosity, wonder and gentle discovery take priority over winning.

## Scope and status

Draft for approval. Three.js, free 3D swimming, button-triggered inflation, diverse marine life, cute styling and the supplied fish reference are user-directed. Priorities, controls, numeric targets and release sequencing below are proposed, not validated commitments.

# 01 / Experience & scope

## Audience and goals

Primary: children and families; proposed design target ages 6–12, with adult-friendly relaxation. Players should be able to start swimming without reading a long tutorial, explore without time pressure and understand how to inflate when a shark approaches.

## Core loop

Enter aquarium → swim and observe → encounter a creature or discover an object → optionally inflate, feed or collect → continue exploring. No mandatory objectives or ending.

| Priority                    | Release scope                                                                                                                                                                        |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| P0 • playable prototype     | Desktop browser, one large tank, Puffy, 3D movement and camera, inflation, sharks, rays, sardines, jellyfish, peaceful mode, bubbles, swaying plants and light rays.                 |
| P1 • polished first release | Coral and kelp zones, viewing gallery, gentle encounters, caustics, ambient audio, day/night, glowing creatures, shells and pearls, journal, feeding, photo mode and colour choices. |
| P2 • expansion              | Shipwreck, jelly cavern, glass tunnel, turtles, octopuses, clownfish, moray eels, touch controls and optional additional habitats.                                                   |

## Non-goals

No combat, gore, lives, forced missions, leaderboards, advertising, purchases, multiplayer or chat in the first release. No exact architectural replica or implied affiliation with Singapore Oceanarium.

## Player stories

As a child, I can swim anywhere within the tank and feel safe. As a curious explorer, I can approach animals and learn about them. As a relaxed player, I can turn off danger and enjoy the scenery. As a creative player, I can take a photo of my fish.

# 02 / Player character & controls

*Original reference photograph: see original PRD or accompanying media bundle.*

Original user-supplied photographic reference. Preserve tan/gold colouring, dark freckles, pale belly, wide-set eyes, smiling mouth and translucent fins.

## FR-01 • Puffy

Build a true 3D model with rounded body, expressive eyes, tiny fins and soft spikes. Animate idle bobbing, blinking, fin flutter, swimming, surprised expression, inflation, relief, chewing and discovery celebration. Use a simplified procedural model first; refine toward the concept artwork.

## FR-02 • Movement and camera

| Input                | Action                                 |
|----------------------|----------------------------------------|
| W / A / S / D        | Swim relative to camera                |
| Space / Ctrl         | Rise / dive                            |
| Mouse drag           | Orbit third-person camera              |
| F / on-screen button | Toggle inflation                       |
| Shift / E            | Boost / interact                       |
| C / H / P / Esc      | Camera mode / hide HUD / photo / pause |

Use acceleration, damping and soft tank boundaries. Camera follows smoothly without clipping; offer reduced motion and adjustable sensitivity. First-person and cinematic modes are P1.

# 03 / Inflation & marine ecosystem

## FR-03 • Inflation and gentle danger

In adventure mode, nearby curious sharks trigger a friendly visual warning. F toggles inflation: proposed 2× body diameter, 0.6-second expansion, reduced speed, gentle upward buoyancy, rounded spikes and a bubble burst. Proposed stamina: 8 seconds inflated, 5 seconds to recharge. Deflate automatically when depleted. Sharks retreat when Puffy is inflated. If caught while uninflated, a bubble transition returns Puffy to a safe location; discoveries are retained. Peaceful mode is default and disables pursuit and stamina limits.

## FR-04 • Living creatures

| Creature               | Behaviour                                                             |
|------------------------|-----------------------------------------------------------------------|
| Shark • P0             | Patrol, curiosity, approach and retreat; no biting animation.         |
| Stingray • P0          | Glide above sand; gently flap wings.                                  |
| Sardines • P0          | School using cohesion, separation and alignment; scatter near player. |
| Jellyfish • P0         | Drift and pulse; soft glow; avoid contact penalty in peaceful mode.   |
| Turtle / octopus • P2  | Slow roaming / hiding and emerging.                                   |
| Clownfish / moray • P2 | Anemone habitat / rock crevices.                                      |

All creatures stay inside habitat boundaries and avoid major obstacles. Use independent swim cycles and varied sizes. In adventure mode jellyfish contact may cause a harmless bounce, not injury.

## Acceptance

Player can inflate and deflate repeatedly; a shark visibly retreats on inflation; peaceful mode prevents pursuit; a caught player returns safely; all four P0 species animate continuously without leaving the tank.

# 04 / Aquarium & signature details

## FR-05 • Singapore-inspired environment

Start with a panoramic open-ocean tank: deep blue water, broad acrylic viewing window, sandy floor, layered rocks, coral islands and open swimming space for large rays and sharks. Add a softly lit visitor gallery beyond the glass and distinct reef, kelp and jelly areas in later passes. The reference is inspiration, not a verified floor plan.

## FR-06 • Small details that make it special

| Detail                 | Expected experience                                                                                       |
|------------------------|-----------------------------------------------------------------------------------------------------------|
| P0 • Water atmosphere  | Drifting particles, bubble streams, gentle currents, swaying seaweed, soft light shafts and distance fog. |
| P1 • Light and time    | Animated caustic patterns; optional day/night cycle and glowing jellyfish/corals.                         |
| P1 • Soundscape        | Quiet underwater ambience, soft bubble pops, gentle discovery chimes; mute and volume controls.           |
| P1 • Hidden treasures  | Shells and pearls tucked near rocks; optional collection, no timer or penalty.                            |
| P1 • Feeding           | Interact with floating food; Puffy chews happily and nearby fish gather.                                  |
| P1 • Discovery journal | Unlock short, accurate animal facts on encounter; readable text and icons.                                |
| P1 • Photo mode        | Hide HUD, freeze or slow simulation, orbit camera, save image locally.                                    |
| P1 • Customisation     | Unlock or freely select friendly colour variants; retain original default design.                         |

## Visual and audio guardrails

Rounded silhouettes, warm accents, turquoise and deep-blue gradients, clear visibility and gentle sound levels. No jump scares, rapid flashes or aggressive music. Avoid excessive particles that obscure navigation.

# 05 / Interface & engineering

## FR-07 • Interface

Start screen: Play, mode selector, settings and short controls guide. In-game: small inflate button, optional stamina meter, contextual interaction prompt and friendly danger cue. Pause menu: resume, restart, sound, graphics, motion settings and exit. Use readable text, keyboard focus, icons plus labels and high-contrast controls.

## Technical architecture

| Layer     | Proposed implementation                                                                                                      |
|-----------|------------------------------------------------------------------------------------------------------------------------------|
| Runtime   | Three.js + JavaScript or TypeScript, Vite, WebGL2, requestAnimationFrame with delta-time updates.                            |
| Scene     | Scene manager, camera rig, lights, fog, tank geometry, collision volumes and habitat zones.                                  |
| Entities  | Player controller, inflation state machine, fish agents, schooling system and animation manager.                             |
| Rendering | Shared geometry/materials, instanced small fish and particles, level of detail, capped pixel ratio and adjustable quality.   |
| Assets    | Procedural meshes for prototype; glTF/GLB models and AnimationMixer for refined assets. Original or licensed audio/textures. |
| State     | Local storage for settings, journal and collections; reset option. No account or server required.                            |
| Delivery  | Static browser build; npm install, npm run dev, npm run build; README and asset credits.                                     |

## Non-functional requirements

Proposed targets: 60 FPS at 1080p on a defined mid-range desktop, at least 30 FPS on low quality; initial load under 10 seconds on a 25 Mbps connection; 15-minute session without crash. Benchmark hardware and asset budgets must be agreed before sign-off. Support current desktop Chrome and Edge first.

No personal data collection, tracking, external chat or public sharing by default. Audio starts only after user interaction. Provide a clear message if WebGL is unavailable.

# 06 / Delivery & validation

| Milestone              | Exit criteria                                                                                               |
|------------------------|-------------------------------------------------------------------------------------------------------------|
| M1 • Swim prototype    | Tank, procedural Puffy, movement, camera, inflation and four species playable.                              |
| M2 • Living aquarium   | Schooling, gentle danger, peaceful mode, particles, plants, lighting and performance controls.              |
| M3 • Delight features  | Refined art, sound, day/night, journal, feeding, collectibles, photo mode and customisation.                |
| M4 • Release candidate | Browser QA, accessibility checks, child-friendly usability review, performance benchmark, build and README. |

## Release acceptance checklist

AC-01: Start and swim in all six directions; no camera or boundary escape. AC-02: Inflate using F and UI button; stamina and shark response match mode. AC-03: All P0 animals swim and school appropriately. AC-04: Peaceful mode remains safe; adventure recovery retains progress. AC-05: All P1 features work before polished release. AC-06: Settings persist after reload; mute and reduced motion work. AC-07: Meet agreed performance targets and pass a 15-minute soak test.

## Success measures (proposed)

At least 4 of 5 supervised first-time testers can swim and inflate within two minutes without assistance; at least 4 of 5 describe the experience as friendly or relaxing. Collect feedback manually with appropriate consent, not through child tracking.

## Risks and open decisions

Model fidelity versus browser performance; many fish and transparent effects may reduce FPS. Mitigate with instancing, simplified geometry and quality tiers. Confirm age range, final title, target devices, tank layout, danger defaults, art budget and release scope. Schedule and cost remain TBD.

## References

Singapore Oceanarium: https://www.singaporeoceanarium.com/en.html (environment inspiration). Pufferfish photo: Eli Martinez / @sdmdiving, https://www.instagram.com/p/DJ-1tiuxMw-/ (user-supplied reference). Cartoon concept: generated in this conversation. Confirm rights before distributing reference imagery; game assets should be original or licensed.

# 07 / Approved feature updates through v0.4

The following requirements extend the original specification. The v0.4 package README documents their implementation; live behavior remains to be verified. Where the original specification conflicts with these updates, the newer requirements take precedence.

| ID | Release | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-08 | v0.2 | Live top-down fictional aquarium map | M toggles map; Puffy direction, depth, remaining treasures and larger animals update as player moves. |
| FR-09 | v0.2 | Expanded marine ecosystem | Add 4 turtles, 3 moray eels, 8 crabs, 14 clownfish and 3 octopuses; journal records encounters. |
| FR-10 | v0.2 | 30 treasures across six types | Five each of pearls, seashells, sea glass, star charms, golden coins and treasure chests; collect on approach. |
| FR-11 | v0.3 | Animal interactions | Eight baby turtles follow four adults; six clownfish can accompany Puffy; nearby crabs blow bubbles. |
| FR-12 | v0.3 | Secret reef exploration | Two shipwrecks (Sunken Star, Little Lost Ship) and two caves (Moonbeam Cave, Bubble Grotto); eight existing treasures placed within them; discovered sites appear on map. Increase seabed coral density while preserving swimming routes. |
| FR-13 | v0.3 | Rotating soundtrack | Four original relaxing synthesized melodies rotate automatically; independent music and effects toggles; audio begins after player interaction. |
| FR-14 | v0.3 | Permanent treasure book | B opens book; treasure IDs, animal discoveries and secret locations persist locally; reset requires confirmation. |
| FR-15 | v0.4 | Nursery and seahorse garden | 18 baby clownfish in southwest nursery and eight seahorses in eastern garden; both attractions labeled on map. |
| FR-16 | v0.4 | Bubble playground | Six rings register traversal through their centers, turn gold on completion and unlock a reward when all are completed. |
| FR-17 | v0.4 | Magical night and visitor interactions | 360 plankton particles brighten near Puffy at night; nine visitors wave when approached behind panoramic glass. |
| FR-18 | v0.4 | Appearance rewards | Eight looks total; four available initially, four unlock at 5, 15, 30 treasures and six completed rings respectively. Selected look persists. |
| FR-19 | v0.4 | Portable saves | Export/import JSON containing treasure IDs, locations, animal discoveries, ring progress and selected appearance; import replaces collection after confirmation. No cloud account. |

## Current delivery and verification status

- Current package: `Puff_and_Drift_v0.4.zip` (Little Wonders). Static HTML/JavaScript, Three.js 0.160.0 via jsDelivr, WebGL hardware acceleration; extract and open `index.html` in Chrome or Edge. Internet required for CDN loading. Vite/npm and refined GLB assets remain proposed architecture, not current prerequisites.
- Additional controls: M = map; B = treasure book; Looks button = cycle unlocked appearances.
- Save data uses localStorage; file URL behavior varies by browser and folder. Export backups before upgrades.
- Package README reports JavaScript syntax validation; live WebGL, audio, performance and save persistence have not been verified. Procedural models remain simplified; solid scenery collision is not implemented.
- Release gate: manually verify FR-08–FR-19 and original acceptance criteria in Chrome/Edge; test save/reload and export/import; verify child-friendly visuals, sound, controls and performance.

## Proposed future scope (v0.5; not yet approved or implemented)

Playful dolphins, secret coral kingdom, unlockable accessories, occasional magical events, improved character expressions, swimming animation, coral diversity and aquarium visual fidelity.
