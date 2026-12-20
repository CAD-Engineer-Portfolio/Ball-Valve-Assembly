# Ball Valve Assembly

3D mechanical assembly of a threaded ball valve with stem, packing nut, and ON/OFF lever handle in **SolidWorks 2021**.

![Ball Valve Assembly](ball-valve.jpg)

## Assembly Components
- Hex-ended valve body and end adapter (`Part3` — fixed base, `Part2`)
- Internal valve stem and packing nut (`Part1`, `Part4`)
- Lever handle with embossed `ON / OFF` and `BALL VALVE` markings

## Part Modelling Details
- **Valve Body & End Adapter:** Combined cylindrical body and hexagonal wrench flats (`Boss-Extrude`, `Revolve`, `Cut-Extrude`)
- **Stem & Packing Nut:** Stepped cylindrical stem with hexagonal packing nut
- **Lever Handle:** Bent sheet-metal/extruded handle profile with recessed/embossed surface text

## Assembly Details
- Multi-part valve assembly (5 component instances)
- `Concentric` and `Coincident` mates aligning end adapters, stem, packing nut, and lever handle
- Units: MMGS

## Surface & Detailing
- Stepped cylindrical-to-hexagonal body transitions
- Smooth handle bend radii and surface-embossed `ON / OFF` directional markings
