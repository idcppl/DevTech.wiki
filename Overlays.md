# Import
Constant Overlays
`import mods.devtech.machines.Overlays;`

Custom Overlays
`import mods.devtech.OverlayRenderer;`

OverlayFaces
`import mods.devtech.OverlayFace;`

## Get
```zs
Overlays.get(string as name);
```

## Overlay Names
* coal_boiler
* lava_boiler
* solar_boiler
* primitive_blast_furnace
* coke_oven
* alloy_smelter
* furnace
* electric_furnace
* extractor
* compressor
* hammer
* macerator
* amplifab
* arc_furnace
* assembler
* autoclave
* bender
* brewery
* canner
* centrifuge
* chemical_bath
* chemical_reactor
* cutter
* distillery
* electrolyzer
* electromagnetic_separator
* extruder
* fermenter
* fluid_canner
* fluid_extractor
* fluid_heater
* fluid_solidifier
* forge_hammer
* forming_press
* lathe
* microwave
* mixer
* ore_washer
* packer
* unpacker
* plasma_arc_furnace
* polarizer
* laser_engraver
* sifter
* thermal_centrifuge
* wiremill
* diesel_generator
* gas_turbine
* steam_turbine

## Custom Overlays
Not fully implemented yet, was only testing it for now.
```zs
OverlayRenderer.newOverlay(path as string, firstFace as OverlayFace, secondFace as OverlayFace);
```

## Overlay Faces
* FRONT
* BACK
* TOP
* BOTTOM
* SIDE