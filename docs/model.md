# WFDS: model and integration guide

The Wildland–Urban Interface Fire Dynamics Simulator extends NIST’s Fire Dynamics Simulator to vegetation fuels. Forest Service and NIST research use this lineage to study fire behaviour and wildland–urban interactions.

## Formulation and scientific context

Large-eddy simulation of buoyant flow is coupled to heat transfer, combustion and thermal degradation of vegetative fuels. The 2007 grassland-fire paper is a foundational model and evaluation source.

Mell, Jenkins, Gould and Cheney (2007) anchor this profile. Later FDS vegetation formulations and the 2026 Camp Swift evaluation help situate current work, without implying that all releases have identical equations or coverage.

## Inputs and outputs

**Inputs.** A three-dimensional computational mesh; vegetation geometry and thermal properties; wind and boundary conditions; ignition; combustion, radiation and solver settings.

**Outputs.** Flow, thermal, combustion and fuel diagnostics. Define the fuel-consumption or thermal criterion used for burned area before projecting outputs into a cumulative two-dimensional perimeter.

## Scope and limitations

The Forest Service explicitly describes incomplete validation. Historical WFDS branches and current FDS vegetation capabilities need version-specific treatment; prescribed fire spread and physics-based spread are different experiment modes.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a WFDS simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Use the official WFDS project links and matching FDS documentation to select a specific supported implementation. Pin code and vegetation formulation, reproduce its validation example and record mesh sensitivity before tournament use.

**Access and rights.** Inspect the selected FDS/WFDS distribution’s license and third-party notices. A public federal project description does not by itself establish terms for every historical branch or input dataset.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `wfds` as the `model_id` in a genuine WFDS run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. A native/component smoke now runs locally; see [native setup](native.md). An end-to-end historical benchmark adapter and scientific validation remain pending.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [Forest Service WFDS overview](https://research.fs.usda.gov/pnw/projects/wfds)
- [FDS upstream](https://github.com/firemodels/fds)
- [2007 grassland-fire paper](https://doi.org/10.1071/WF06002)
- [2026 FDS / QUIC-Fire evaluation](https://doi.org/10.1071/WF25104)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.

## Native setup update — 2026-12-05

See [native execution](native.md) for the locally verified engine/component smoke, version, build adaptations, receipts and remaining adapter/accuracy gaps. Earlier setup descriptions above describe the integration boundary; they do not replace the dated native execution record.
