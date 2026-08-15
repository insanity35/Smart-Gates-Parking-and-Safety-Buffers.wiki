Smart Gates and Safety Buffers (SGSB)

Welcome to the SGSB Wiki!

Smart Gates and Safety Buffers (SGSB) is a comprehensive infrastructure and immersion modification for American Truck Simulator (ATS). Version 4.1 "Midnight Train" introduces advanced map hookup logic alongside a built-in native dynamic parking framework.
Gate Systems & Trigger Standards

SGSB utilizes precise namespace isolation (/unit/hookup/animated_gate.sii) to overhaul map gates, tollbooths, border security checkpoints, and industrial barriers without conflicting with base game assets or major map combos like ProMods and Reforma.

    High-Speed E-Tolls: 125.0m – 135.0m trigger range with 130°–140° orientation tolerance.

    Cash Toll Ramps: 20.0m stop-and-go range with 50° orientation tolerance.

    Secure Industrial Sites & Mines: 15.0m strict guard-check range with 90° orientation tolerance.

    Bridge & Lock Gates: 25.0m range with specialized iron sound routing (/sound/world/gate_iron.soundref).

    Western, Mountain, & Midwest DLC Expansions: Regional panorama gates and standard sliding gates across base map and state expansions utilize 125.0m to 135.0m.
  
    Directional Rotary & Swing Gates: Standard rotary and swing gate configurations (Group 4) operate at a 125.0m trigger distance.  

    City & Park Gates: Scenic and municipal park gates in Southern and regional expansions use a 125.0m range

Native Dynamic Parking System

The native dynamic parking framework manages spatial clearance, lot snapping, and staging queues entirely on custom isolated namespaces.

    Rest Stops & Truck Stops: 8.0m – 12.0m snap radius for smooth overnight parking UI triggers.

    Company Loading Bays: High-precision 5.0m – 7.0m alignment zones designed to eliminate phantom docking rejections across all parking difficulty tiers.

    Weigh Stations: Regulates queue spacing and anti-clipping parameters for inspection lanes.

Installation & Load Order

    Place SGSB41.scs into your ATS mod directory.

    In the Mod Manager, position SGSB near the Top of your list, directly below background maps and the Sound Fixes Pack.

    Ensure no legacy or duplicate gate/parking override mods conflict with the sgsb. namespace.