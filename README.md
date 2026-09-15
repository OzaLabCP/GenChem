# GenChem

Interactive simulators and teaching materials for general chemistry.

## Simulators

| Simulator | File | Description |
| --- | --- | --- |
| Absorption spectroscopy | `simulators/absorption-spectroscopy-simulator.html` | Candy dye lab: dissolve a candy coating, prepare a blank and five standards, calibrate and find λmax, then use a standard curve to determine the dye concentration and identify the reference dye. |

## Embedding a simulator

Each simulator is a self-contained HTML fragment (a `<style>` block, markup, and an
inline `<script>`) rather than a full page. Paste the fragment into a host page or
course platform. The simulators style themselves with the host's CSS custom properties,
so the host should define:

`--background`, `--foreground`, `--card`, `--border`, `--input`, `--muted`,
`--muted-foreground`, `--primary`, `--primary-foreground`, `--ring`,
`--font-size-base`, and the accent colors `--blue`, `--green`, `--orange`,
`--purple`, `--red`, `--yellow`.
