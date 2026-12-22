# DeltArch assessment

Reviewed 2026-12-22 against `5ac75c589b623a5935a5da3838043e4d61bfd2e6`. Static review only.

Fork of an upstream collection of RetroArch overlay configs and images that mimic a popular iOS emulator's controller skins for several classic consoles; nearly all content and the README's to-do list of additional systems are upstream. The single fork commit adds an extended edge-to-edge SNES portrait overlay and modifies the shared SNES portrait pause image. Gaps: the new overlay reuses the original portrait overlay's internal name, the edited pause image is also used by the original portrait config, and the README does not mention the new layout. Tablet images ship without matching configs, but that is upstream state.

## Evidence

- `README.md`
- `SNES/phone_edge_to_edge_portrait_extended.cfg`
- `SNES/phone_edge_to_edge_portrait_extended.png`
- `SNES/phone_edge_to_edge_portrait_pause.png`
- `SNES/phone_edge_to_edge_portrait.cfg`

## Initial suggestions

- [Separate the extended SNES portrait overlay from the original](cards/11935ff7-7012-5880-8207-9e8741eabb5b.md)
- [Document the extended SNES portrait layout](cards/86d515f5-bd86-5228-a377-1a8b4dd46c28.md)
