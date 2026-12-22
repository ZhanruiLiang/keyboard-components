# Keyboard Components

A collection of 3D CAD (`.step` / `.stp`) models for mechanical keyboard components, including Cherry MX switches, hot-swap sockets, and keycap profiles.

## Contents

### Switches & Sockets

| File | Description | Format |
| --- | --- | --- |
| `Kailh-CherryMX-Socket.step` | Kailh hot-swap socket for Cherry MX switches | STEP AP214 |
| `switch-mx-complex.step` | Detailed Cherry MX PCB-mount switch (`SW_Cherry_MX_PCB_cp`) | STEP AP214 |
| `switch-mx-simple.step` | Lightweight / simplified Cherry MX switch | STEP AP214 |

### Keycaps

- [`keycaps/mda/`](keycaps/mda/README.md) — Individual MDA profile keycap `.step` models (R1–R5, 1u through 6.25u) split from Keychron's official MDA profile reference assembly (`source/mda_profile_20260410.stp`). See [keycaps/mda/README.md](keycaps/mda/README.md) for the coordinate system, dimensions, and upstream licence details.

## Repository Layout

```text
keyboard-components/
├── Kailh-CherryMX-Socket.step
├── switch-mx-complex.step
├── switch-mx-simple.step
├── keycaps/
│   └── mda/
│       ├── README.md
│       ├── mda_r*.step
│       └── source/
│           └── mda_profile_20260410.stp
└── README.md
```

## Licensing

Third-party CAD models retain their respective upstream licences. Refer to subdirectory READMEs (such as [`keycaps/mda/README.md`](keycaps/mda/README.md)) for attribution and licence terms.
