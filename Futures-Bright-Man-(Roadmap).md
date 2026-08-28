LEGACY MILESTONES (v1.0 - v4.0)
From the initial launch to the stable 4.0 architecture, SGSB rapidly established its core infrastructure:

    Foundation & Gate Logic: Introduced baseline Smart Gate mechanics, custom safety buffers, and improved animation triggers.

    Toll & Checkpoint Overhaul: Reworked spatial triggers for cash tolls and border checkpoints across all DLC states.

    Dynamic Parking Integration: Replaced static vanilla parking with custom parked vehicle physics and variable fleet spawning.

    Collision & Hookup Standardization: Addressed base-game geometry bugs, fixed collider references, and unified trigger distances.

RECENT UPDATES & COMPLETED RELEASES (v4.1 - v4.2)

[v4.2] Major Fleet & Physics Optimization (Completed / Live)

    Syntax & Formatting Overhaul: Completely restructured unit identifiers (cont_truck, agri_truck, const_truck, etc.) to resolve engine parser limitations and eliminate unit name format errors.

    Engine Stability Fixes: Stripped all hidden non-breaking space characters (\u00A0) and standardizing indentation to prevent Prism3D parsing crashes.

    Fleet Value Tuning: Refined probability distributions, visibility flags, and low-poly constraints across all 49 distinct parked vehicle profiles.

[v4.1 Series & Hotfixes]

    Nighttime Fleet Density & Weigh Station Flow: Scaled weigh station check probability to 20% (0.2), applied a 7% global spawn weight multiplier, and optimized dawn/dusk transition windows.

    Gate Colliders & State Hookups: Pointed custom gates (ag_nv_wstg, ag_suncrops) to proper .pmc files; unified animation trigger distances across IL, KS, MT, NM, OK, OR, TX, and WY DLCs.

    Midnight Train (v4.1.2): Separated generic package vans into dedicated company profiles for FedEx and DHL (transit.fedex, transit.dhl) and optimized cash toll/security checkpoint triggers.

CURRENT FOCUS & ACTIVE TESTING

    Live Verification: Running real-time game logs and error-tracking diagnostics on the freshly patched v4.2 parked_vehicle.sii build to guarantee zero console warnings or load failures.

WHAT'S COMING NEXT

[v4.3] South Dakota Integration & Framework Rebase

    Architecture Alignment: Updating baseline framework structures to ensure seamless map compatibility and hookup integration for upcoming ATS expansions.

    Map Mod Presets: Building automated configuration profiles and compatibility patches for major regional map projects.

[Phase 2] Expanded Gate, Barrier & Dynamic Parking Varieties

    New Industrial Assets: Introducing bi-parting security gates, heavy-duty sliding warehouse doors, and specialized railway crossing arms utilizing the updated unit structure.

    Randomized Depot Bays: Expanding the dynamic parking system to support randomized trailer spawns, varying bay occupancy, and lived-in depot variations.

    Audio Integration: Implementing distinct mechanical sound profiles for barrier arms, pneumatic safety buffers, and dynamic parking slot engagement cues.

[Phase 3] Enhanced Multiplayer Synchronization & Scale Integration

    Convoy State Sync: Optimizing server-side state replication for animated gates and dynamic parking bay occupancy during multi-player sessions.

    Weigh Station Queues: Fine-tuning anti-clipping parameters, staging queues, and spacing rules for inspection lanes during heavy traffic events.