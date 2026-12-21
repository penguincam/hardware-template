# OSHWA certification checklist

The Open Source Hardware Association runs a self-certification program for open hardware products. A certified product may carry the OSHWA mark. The rows below come from the OSHWA requirements page and its hardware, software, documentation and branding checklists at certification.oshwa.org, read on December 20, 2026. The template itself is not a product and is not certified. A repository stamped from it uses this list before it asks for certification.

| Requirement | What the template gives | What a stamped repository does |
|---|---|---|
| The product follows the Open Source Hardware Definition, and every part in the creator's control is open | Designs under CERN-OHL-W-2.0, tool code under GPL-3.0-or-later | Keeps every design file it owns public under those licences |
| The hardware has a licence OSHWA recommends: CERN-OHL-P-2.0, CERN-OHL-S-2.0, CERN-OHL-W-2.0, Solderpad or TAPR | CERN-OHL-W-2.0 | Keeps it, or records a change in `docs/LICENSING.md` and `REUSE.toml` |
| Original design files are public in editable form | Dhall parameters and build123d sources, with STEP export | Publishes its sources. A design kept in a proprietary CAD format is also published as STEP |
| A bill of materials is public | None | Publishes one for each product version |
| Documentation is under an open licence | `docs/` under CERN-OHL-W-2.0 | OSHWA names Creative Commons licences as examples. Whether it accepts CERN-OHL-W-2.0 for documentation is not confirmed |
| Software needed to run the hardware is public under an OSI-approved licence | Tool code under GPL-3.0-or-later | Does the same for firmware and control software the product needs |
| Third-party closed parts are marked, and their datasheets can be shared | `third_party/README.md` records the source and licence of each file | Lists each closed part and links its datasheet |
| Design files are linked from the product or its documentation | `NOTICE` says how to mark the Source Location | Marks each product as `NOTICE` says |
| The hardware carries a version number or release date | None | Marks each product with the release or tag it was made from |
| Brand names are original, and a trademark lawyer was consulted or the marks registered | None | The owner decides. OSHWA lists this as a branding checklist item |
| Each product is self-certified and registered, and the certification is renewed each year | None | The owner applies at certification.oshwa.org for each product version |
