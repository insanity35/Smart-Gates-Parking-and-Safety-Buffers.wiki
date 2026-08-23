Smart Gates, Parking and Safety Buffers (SGSB)
Official Wiki & Documentation — v4.1.4 "Weigh Station Balance & Fleet Flow"

Target Environment: American Truck Simulator (ATS)

Target Master File Paths:

    /unit/hookup/animated_gate.sii

    /def/world/trigger_action.sii (Weigh Station & Toll Compliance)

    /unit/hookup/animated_gate.dlc_*.sii (State DLC Overrides)

    /unit/hookup/parked_vehicle.sii (Fleet & Parking Density)

Compatibility: ATS Base Map, All State DLCs, & Major Map Combos (ProMods / Reforma)
[1] Core Parameter Standards — Gates & Colliders

    Universal High-Speed Approach Range: Standardized to 125.0m across Illinois (dlc_il), New Mexico (dlc_nm), and Texas (dlc_tx) panorama, underground, and construction fence gates.

    Extended Trailer Clearance Range (Oregon): 135.0m (metal_01 heavy metal storage door) to completely prevent late-opening trailer tail-swing clipping.

    Pneumatic & Short-Range Industrial Range: Increased from 15.0m to 17.0m across Kansas (ag_ks_salt, ag_ks_air), Montana (ag_mt_gfll), Oklahoma (ag_pf_busf), and Wyoming (ag_wy_mine, ag_wy_ref) for smoother activation pacing.

    Guard-Check / Security Range: 20.0m (Borders, Ports, Mines).

    Stop-and-Go Range: 25.0m (Cash Toll Ramps, River Locks, Floodgates).

    Orientation Tolerance: 50° (Cash Tolls) to 90° (Security) and 130° – 140° (Standard Panorama).

    Collider Geometry Enforcement: Explicit .pmc physical collider file verification (Fixed .pmg path errors on ag_nv_wstg and ag_suncrops).

[2] Weigh Station Balance & Scale Compliance Controls (v4.1.4 New Addition)

    Target File Path: /def/world/trigger_action.sii

    Check Probability (trig_action.weigh / trig_action.weigh_req): Reduced from vanilla 60% (0.6) down to a realistic 20% (0.2) check rate, giving long-haul truckers smoother cross-country pacing.

    Toll Preservation: Integrated full native toll definitions (trig_action.toll_exit, trig_action.toll_mid) alongside scale rules to guarantee zero toll booth breakage across map mods.

[3] Dynamic Parking & Fleet Density Optimizations (v4.1.4 Additions)

    Global Density Bump: Clean 7% spawn weight multiplier applied across all vehicle classes to fill out empty background lots and scenic turnouts without duplication spam.

    Broadened Time Windows: Replaced hard 0.0 drop-offs with low "bleed-over" probability values across day and night cycles to eliminate dawn/dusk pop-in.

    Municipal Night Shift Flipped: City sweepers and garbage trucks locked to the graveyard shift with nighttime probabilities (0.85), lowering daytime presence for peak realism.

    Render Distance Optimization: Integrated engine parameter uset g_lod_factor_parked "1.1" to pull background culling distances out just far enough to catch parked assets before entering the immediate field of view.

    AI Traffic Purge: Stripped all legacy configuration blocks and fallback references for the deprecated traffic.tesla unit.

[4] Group Structure Index & Category Standards

    Group 1: Toll Booths — Cash Lanes (Stop-and-Go Range)

        Units: anim_gate3r, anim_gate3l, anim_gate01, anim_gate01.2m, anim_gate02

        Trigger Distance: 25.0m | Orientation: 50°

    Group 2: Toll Booths — EZ-Pass / E-Toll (High-Speed Range)

        Units: anim_gate4r, anim_gate4l, anim_gatm02, anim_gate.soda_ash, anim_gate.soda_ash2, ag_ks_etoll

        Trigger Distance: 125.0m | Orientation: 130°

    Group 3: Base Map & Western / Mountain Expansions (OR, WA, ID, MT, WY, UT, NM, NV)

        Units: ani_slide_01 through ani_slide_3f, Oregon Slide 4 variants (an_slide_f4f, an_slide_b4f), wa_gate_1-3, regional panoramas

        Trigger Distance: 125.0m (Panorama/Standard), 17.0m (Pneumatic Industrial in MT/WY)

    Group 4: Directional Rotary / Swing Gates & Heavy Doors

        Units: ag_rotate_ld through rb, metal_01, metal_rev_01

        Trigger Distance: 125.0m (Rotary) / 135.0m (metal_01 in Oregon)

    Group 5: Midwest & Illinois DLC Expansions (KS, NE, MO, IA, IL)

        Units: ag_ks_agri, ag_ks_salt, ag_ks_air, ag_ne_memorial_cem, ag_il_chic, ag_il_sprg, ag_il_chund, ag_il_fence

        Trigger Distance: 125.0m (Standardized across IL/MO/IA/NE), 17.0m (KS Industrial)

    Group 6: Southern DLC Expansions (OK, TX, AR, LA) & Toll Ramps

        Units: ag_ok_stroud, ag_pf_busf, ag_la_mandeville_toll, Texas Panorama/Oilfield/Border/Port units (16 total)

        Trigger Distance: 25.0m (Tolls), 17.0m (Depot), 125.0m (Texas Panoramas)

    Group 7: Special Dynamic Movers & Bridge Gates (Illinois / River Locks)

        Units: ag_il_bridge_gate_1, ag_il_bridge_gate_2, ag_la_lock_gate_02, ag_la_river_floodgate

        Trigger Distance: 25.0m | Audio: /sound/world/gate_iron.soundref

    Group 8: Secure Industrial Sites, Mines, Refineries, Ports & Border Checkpoints

        Units: ag_tx_oil, ag_tx_border, ag_tx_brownsville_port, ag_tx_galveston_port, ag_la_cameron_lng, ag_prefab_mine, ag_prefab_bus_factory

        Trigger Distance: 20.0m (Strict Guard-Check) | Orientation: 90°

    Group 9: Upcoming / Future State Expansions (Placeholders)

        Units: North Dakota, Indiana, South Dakota framework integration (Pending)

[5] Dynamic Parking & Lot Standards / Probability Schedules

    Parking Group A: Rest Stops & Scenic Truck Parking

        Units: park_spot_standard, rest_stop_box_med, us_truck_stop_prefab_slot

        Snap / Activation Radius: 10.0m | Orientation: 30°

    Parking Group B: Company Loading Bays & Docks

        Units: depot_prefab_dock_slot_a through c, logistics_back_bay_box

        Snap / Activation Radius: 6.0m | Orientation: 15° (High precision for Class 3 parking difficulty)

    Parking Group C: Weigh Stations & Inspection Staging Lanes

        Units: scale_staging_box, inspection_queue_slot

        Snap / Activation Radius: 12.0m | Orientation: 45°

    Parking Group D: Time-of-Day Traffic Weighting Schedules (v4.1.4 Updates)

        Municipal Sweepers (city.sweeper): Rebalanced to 0.6 Night / 0.3 Day.

        Passenger Cars & Police: Daytime baseline boosted to 1.5.

        Trucks & Trailer Combos: Daytime 0.85 / Nighttime 0.55.

        SUVs & Pickups: Daytime baseline 3.7 / Nighttime 1.2.