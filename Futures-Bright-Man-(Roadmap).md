======================================================================
                 SGSB DEVELOPMENT STATUS & ROADMAP
======================================================================

----------------------------------------------------------------------
 LEGACY MILESTONES (v1.0 - v4.0)
----------------------------------------------------------------------
From the initial launch to the stable 4.0 architecture, SGSB rapidly evolved to establish its core infrastructure:
- Foundation & Gate Logic: Introduced the baseline Smart Gate mechanics, custom safety buffers, and improved animation triggers.
- Toll & Checkpoint Overhaul: Reworked spatial triggers for cash tolls and border checkpoints across all DLC states, expanding activation radiuses to prevent clipping on heavy-haul setups.
- Dynamic Parking Integration: Replaced static vanilla parking with the first iterations of custom parked vehicle physics, introducing variable fleet spawning.
- Collision & Hookup Standardization: Addressed base-game geometry bugs, fixed collider references, and unified trigger distances globally to pave the way for the 4.1 series.

----------------------------------------------------------------------
 RECENT UPDATES (v4.1 Series)
----------------------------------------------------------------------

[v4.1.4] Nighttime Fleet Density & Weigh Station Flow
- Modular Scale Compliance: Safely dropped weigh station check probability to 20% (0.2) inside trigger_action.sii while preserving native toll booth and gate mechanics.
- Global Density Bump: Applied a clean 7% spawn weight multiplier across all parked vehicle profiles to subtly populate empty background lots.
- Broadened Time Windows: Replaced hard 0.0 drop-offs with low "bleed-over" probabilities, eliminating mass-extinction pop-ins during dawn and dusk transitions.
- Municipal Night Shift: Flipped city sweepers and garbage trucks to a night-dominant spawn probability (0.85), lowering daytime presence.
- Draw Distance Optimization: Integrated 'uset g_lod_factor_parked "1.1"' for smoother background asset loading without a performance tax.

[v4.1.3] Gate Colliders & State Hookups
- Collider Fixes: Pointed custom gates (ag_nv_wstg, ag_suncrops) to proper .pmc collider files instead of geometry .pmg.
- State Standardization: Unified animation trigger distances (125.0m for panoramas, 17.0m for short-range pneumatics) across IL, KS, MT, NM, OK, OR, TX, and WY DLCs.
- Legacy Purge: Completely removed outdated reference blocks and fallback profiles for the deprecated traffic.tesla unit.

[v4.1.2] "Midnight Train" (Released)
- Fleet Segmentation: Separated generic package vans into dedicated company profiles for FedEx and DHL (transit.fedex, transit.dhl).
- Spatial Triggers: Optimized trigger distances for cash tolls (25.0m), security checkpoints (20.0m), and Oregon Slide 4 variants (33.0m).
- Code Clean-up: Streamlined Prism3D syntax, metadata, and comment blocks.

----------------------------------------------------------------------
 WHAT WE ARE WORKING ON RIGHT NOW
----------------------------------------------------------------------

[v4.1.5] Hotfix & Live Telemetry
- Live Testing: Conducting real-time telemetry testing during a cross-country K100 flatbed run from Campbell River to Hobbs, NM.
- Hotfix Window: Prepping a targeted micro-patch (v4.1.5) to iron out any edge-case pathing anomalies, collider issues, or spawn oddities discovered during the live test session before closing out the 4.1 branch.

----------------------------------------------------------------------
 WHAT'S COMING
----------------------------------------------------------------------

[v4.2] South Dakota Launch & Game Rebase
- Framework Rebase: Complete architecture overhaul to align with American Truck Simulator v1.61.
- South Dakota DLC Integration: Full map compatibility, hookup integration, and asset alignment for the South Dakota expansion.

[Phase 1] Post-Release Optimization & Analytics
- Trigger Feedback: Collecting community telemetry regarding extended trigger range parameters and hold timers across complex heavy-haul and multi-axle setups.
- Parking Snap & Docking: Monitoring user data on rest area snap radiuses and high-precision company bay alignment tolerances.

[Phase 2] Expanded Gate, Barrier & Dynamic Parking Varieties
- New Industrial Assets: Introducing bi-parting security gates, heavy-duty sliding warehouse doors, and specialized railway crossing arms utilizing the updated unit structure.
- Randomized Depot Bays: Expanding the dynamic parking system to support randomized trailer spawns, varying bay occupancy, and lived-in depot variations to eliminate static company yards.
- Audio Integration: Implementing distinct mechanical sound profiles for barrier arms, pneumatic safety buffers, and dynamic parking slot engagement cues.

[Phase 3] Enhanced Multiplayer Synchronization & Scale Integration
- Convoy State Sync: Optimizing server-side state replication for animated gates and dynamic parking bay occupancy to ensure smooth operation when multiple players traverse the same zones in multiplayer sessions.
- Weigh Station Queues: Fine-tuning anti-clipping parameters, staging queues, and spacing rules for inspection lanes during heavy traffic events.
- Map Mod Presets: Building predefined compatibility patches and automated configuration profiles for major map mods (e.g., ProMods Canada) and regional expansions.

