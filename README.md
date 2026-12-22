# ConnectorCanvas™ · LCD cable designer

[Open ConnectorCanvas](https://connectorcanvas.fpd.dev/) · [Start the guided practice cable](https://connectorcanvas.fpd.dev/?tour=1) · [FPD.DEV display engineering](https://www.fpd.dev/?utm_source=github&utm_medium=referral&utm_campaign=github_connectorcanvas&utm_content=readme_home)

A drawing can look correct even when the connector view is reversed. This exercise uses a six-wire sample to show which details should change when you rotate a housing in the preview and lengthen the cable.

## Change the cable length and preserve the pin map

1. Open the guided tour and work on a copy of the sample. Record each conductor’s starting connector and pin, ending connector and pin, and length.
2. Rotate the housing in the preview. Locate pin 1 again and check the connector view against the pin numbers in the table.
3. Change all six lengths from **10 in to 14 in**. Compare the wiring table with the original and review the bill of materials (BOM).
4. Save the copy as a **.cable.json** file. Reopen it and confirm the same six connections appear.

| Check | Before | Expected after editing |
| --- | ---: | ---: |
| Conductors | 6 | 6 |
| Length per conductor | 10 in | 14 in |
| Total specified wire length | 60 in | 84 in |
| Changed pin assignments | 0 | 0 |

The change adds **24 inches of wire** across the six conductors. That total is useful for checking quantities. Actual finished harness length depends on routing, terminations and any service loops.

## Review an LCD harness

- **Orientation** · Compare the mating face and wire-entry face with the manufacturer’s drawing. Mark the latch side and pin 1 at each end.
- **Signal pairs** · Keep each LVDS pair together and check positive and negative polarity at both ends. Match by signal name even when the connector pin numbers differ.
- **Documentation** · Compare the wire CSV, BOM and drawing. Check the housing and contact part numbers, conductor gauge, cut lengths and end-to-end continuity against the intended design.

The tour uses a training sample. Verify actual equipment pinouts before building a harness. For a project review, [contact FPD.DEV](https://www.fpd.dev/contactus?utm_source=github&utm_medium=referral&utm_campaign=github_connectorcanvas&utm_content=readme_contact) with the connector part numbers and desired cable length. Keep proprietary drawings out of public issues.
