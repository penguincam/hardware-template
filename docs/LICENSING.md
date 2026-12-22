# Licensing

This repository carries two licences. Each path falls under exactly one. `REUSE.toml` records the same split in machine-readable form. No recipe checks it.

| Licence | Text | Covers |
|---|---|---|
| CERN-OHL-W-2.0 | `LICENSE-CERN-OHL-W-2.0.txt` | Designs and documentation: everything under `mods/`, `ssot/constants/`, `ssot/materials/` and `docs/`, `README.md`, `NOTICE`, and the files rendered from them (`ssot/generated/`, each mod's `.metadata.yml`, `params.json` and `params.csv`, and its STEP, STL, 3MF and DXF exports) |
| GPL-3.0-or-later | `LICENSE` | Tool code: everything else, including `tools/`, `ssot/types/`, `ssot/render/`, `.githooks/`, `tests/`, `just/`, `justfile`, the Bazel files and `flake.nix` |

`LICENSES/` holds a symbolic link to each licence text under its SPDX name. The REUSE 3.3 specification does not mention symbolic links. `reuse lint` 6.2.0 passes on this tree with the links in place, on 131 of 131 files. It fails when a link is broken or missing. Copyright 2026 Jess Sullivan.

The tool code comes from an earlier private template that its copyright holder licensed under GPL-3.0-or-later. It keeps that licence. The designs and documentation in this repository are offered under CERN-OHL-W-2.0 by their copyright holder.

## What CERN-OHL-W-2.0 asks of you

CERN-OHL-W-2.0 is a weakly reciprocal hardware licence. In short, and the licence text governs:

- You may use, study, modify, make and distribute the design and products made from it.
- If you distribute a product, give each recipient the Complete Source or tell them its Source Location (section 4.1).
- If you distribute a modified design, keep the Notices, add a dated notice of your change and license the modified design as a whole under CERN-OHL-W-2.0 (section 3.3).
- Other material keeps its own licence only when it is External Material (section 1.8). That means it is combined with the covered design only through a documented interface that the covered design describes. It must also not contain or derive from the covered design, except as far as that interface needs. You need not publish the source of External Material (section 4.2).
- When you distribute the combination, material combined in any other way counts as part of the modified design and must be licensed with it. Available Components, such as standard fasteners with published data, keep their own terms (sections 1.7 and 3.3(d)).
- Mark each product with the Source Location as `NOTICE` says. Section 4.1 makes that marking a duty because `NOTICE` specifies it.

A repository stamped from this template describes the interfaces it offers to other parts, such as mounting holes, connector cut-outs and their dimensions, in its mod README or parameters. Without that description no attached part can count as External Material.

Source Location for this repository: <https://github.com/penguincam/hardware-template>

## Third-party files

The template ships no third-party design files. A repository stamped from it adds a third-party file only when its licence allows redistribution, and records it in `third_party/README.md`. A vendor CAD download with no stated licence stays out of the repository: keep a fetch step with its URL and sha256 instead.
