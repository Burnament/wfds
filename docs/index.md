<div class="eyebrow">BURNAMENT / WFDS</div>

# WFDS

**Vegetation-fire computational fluid dynamics.** The Wildland–Urban Interface Fire Dynamics Simulator extends NIST’s Fire Dynamics Simulator to vegetation fuels. Forest Service and NIST research use this lineage to study fire behaviour and wildland–urban interactions.

[Model guide](model.md){ .md-button .md-button--primary }
[Research & citations](literature.md){ .md-button }

## How this model works

Large-eddy simulation of buoyant flow is coupled to heat transfer, combustion and thermal degradation of vegetative fuels. The 2007 grassland-fire paper is a foundational model and evaluation source.

**Comparison context.** The Forest Service explicitly describes incomplete validation. Historical WFDS branches and current FDS vegetation capabilities need version-specific treatment; prescribed fire spread and physics-based spread are different experiment modes.

[Upstream documentation and software](model.md#authoritative-starting-points)

!!! info "Integration status · shared tools ready"
    This is the Burnament model integration repository, separate from upstream
    WFDS. A pinned native/component smoke has executed locally; see [native setup](native.md). Historical benchmark adaptation and validation remain pending. The example below
    uses synthetic polygons and does not measure WFDS skill.

[Run the contract example](getting-started.md) · [Read the shared contract](contract.md)

## From inputs to comparison

<div class="grid cards" markdown>

- **Discover & record**

    Stream or subset input assets. Preserve sources, licenses, citations and exact checksums.

- **Run & reproduce**

    Capture parameters, seed, code commit, container digest and execution environment.

- **Measure & inspect**

    Validate polygon snapshots, calculate area and perimeter, and retain QA with each run.

- **Connect & compare**

    Publish immutable bundles to a shared lake. Join standardized rows across model repositories.

</div>

## Synthetic interchange demonstration

The demonstration grows a square from 100 to 300 metres on a side. Its area increases
from 10,000 to 90,000 m² while its perimeter increases from 400 to 1,200 m.

![Synthetic perimeter versus area: three square snapshots with increasing area and perimeter.](assets/perimeter-area.svg)

[Inspect the example and QA](examples.md)

## What every model contributes

A model adapter supplies elapsed-time polygon snapshots in a declared projected CRS.
The shared layer produces comparable metrics and a provenance-preserving bundle.
The tournament analysis must also match scenario, observation time, resolution and
measurement conventions before drawing conclusions.

[Set up this model integration](getting-started.md) · [Data lake and operations](operations.md)
