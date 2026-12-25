# Assets

No third-party models, textures or sounds yet: vehicles, person, rickshaws, CNGs and buildings are built in code.

| Asset | Source | Licence |
|---|---|---|
| Map data: public/maps/bangladesh/index.json, chunks/ | OpenStreetMap (Overpass), Dhanmondi, Dhaka | ODbL 1.0, attribution shown in game |
| Road signs: public/maps/bangladesh/signs/*.svg | Made for this project | CC0 |
| Facade and shop-front textures: public/maps/bangladesh/textures/*.svg | Made for this project | CC0 |
| Photo textures (1K colour): public/textures/asphalt_02, pavement_03, rocks_ground_02, leafy_grass, painted_plaster_wall, concrete_floor_worn_001 (.jpg) | [Poly Haven](https://polyhaven.com) (polyhaven.com/a/<name>) | CC0 |

| Library | Licence |
|---|---|
| three | MIT |
| @dimforge/rapier3d-compat | Apache-2.0 |
| @types/node (tests only) | MIT |


## Sounds (public/sounds, CC0, from BigSoundBank; see https://bigsoundbank.com/licenses.html)
- petrol.mp3: https://bigsoundbank.com/small-gasoline-engine-s0966.html (Joseph SARDIN)
- road.mp3: https://bigsoundbank.com/car-on-a-road-s1286.html (Joseph SARDIN)
- aston.mp3: https://bigsoundbank.com/acceleration-aston-martin-s0600.html (Joseph SARDIN)
- diesel.mp3: https://bigsoundbank.com/big-diesel-engine-s0967.html (Joseph SARDIN)
- motorcycle.mp3: https://bigsoundbank.com/motorcycle-s0281.html (DenisChardonnet)
- moped.mp3: https://bigsoundbank.com/75-cm3-motorcycle-acceleration-s0603.html (Joseph SARDIN)
- horn.mp3: https://bigsoundbank.com/recent-car-horn-2-s0258.html (DenisChardonnet)
- bushorn.mp3: https://bigsoundbank.com/bus-horn-s3594.html (Joseph SARDIN & Axeline T.)
- door.mp3: https://bigsoundbank.com/car-door-s0655.html (BigSoundBank)
- metal.mp3: https://bigsoundbank.com/iron-bar-falls-2-s0235.html (DenisChardonnet)
- steps.mp3: https://bigsoundbank.com/footsteps-shoe-on-concrete-s0514.html (Joseph SARDIN)
- street.mp3: https://bigsoundbank.com/little-parisian-street-s1713.html (Joseph SARDIN)
- The rickshaw bell and tyre squeal are generated in code.

## Detailed car (High graphics only)
- public/models/concept.glb: CarConcept from https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CarConcept
  (c) 2024 Darmstadt Graphics Group GmbH, Eric Chadwick for model and textures, CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
  Changed in the game: the licence plate and steering emblem (logos) are not shown, glass is simplified, the indicator strip is unlit.
- public/hdri/street_1k.hdr: "Afrikaans Church Exterior", https://polyhaven.com/a/afrikaans_church_exterior (CC0), used for the car's reflections.

## Maps added later
- public/maps/chattogram (Agrabad, bbox 22.3225,91.8065,22.3315,91.8153) and public/maps/manhattan (East Village, bbox 40.7225,-73.9900,40.7315,-73.9793):
  index.json and chunks/ from OpenStreetMap, (c) OpenStreetMap contributors, ODbL 1.0 (https://www.openstreetmap.org/copyright).
  Their config.json, signs and shop fronts are original to this project (CC0).
