# Signal integrity (Rev 2A, simulated)

All figures below come from simulation of the Rev 2A layout, not from measurements. They cover one bridge, connector pad to connector pad, inside a modelled A100-to-A100 channel.

## Results

| Lane | Bridge loss @ 25 GHz | COM 25 Gb/s | COM 28.125 Gb/s | COM 50 Gb/s | Eye height @ 50 Gb/s, BER 1e-12 |
|---|---:|---:|---:|---:|---:|
| RX, typical | 5.2 dB | 11.6 dB | 11.0 dB | **7.1 dB** | 68 mV |
| RX, worst case | 6.4 dB | 9.8 dB | 9.3 dB | **5.7 dB** | 30 mV |
| TX, typical | 4.0 dB | 11.6 dB | 11.5 dB | **7.2 dB** | 61 mV |
| TX, worst case | 5.2 dB | 9.8 dB | 9.4 dB | **5.3 dB** | 32 mV |

A channel passes when COM is at least 3 dB. RX lanes change layer through a via at each connector and run on the bottom layer. TX lanes stay on the top layer.

With white soldermask over the routed section, 50 Gb/s COM is 6.9 / 5.2 dB on RX and 7.2 / 5.4 dB on TX (typical / worst case).

<img src="../images/si_channel.png" alt="Pad-to-pad bridge Sdd21 and Sdd11, RX and TX lanes, 0–40 GHz">

<img src="../images/si_com.png" alt="COM at 25, 28.125 and 50 Gb/s NRZ for RX and TX lanes, typical and worst-case corners">

## Method

| Stage | Model |
|---|---|
| Connector breakouts | 3D full-wave FDTD (openEMS) of a window three pairs wide around the connector pads and vias, cut from the Gerbers. Checked for passivity, reciprocity and energy decay to −40 dB |
| Routed section | 2D field solve of three coupled pairs on the `JLC06121H-3313` stackup, with Djordjevic–Sarkar dielectric dispersion and Hammerstad copper roughness, plus glass-weave skew |
| Channel | A100 die and package, host-board loss, NVLink connector, the bridge, and NEXT/FEXT from neighbouring pairs |
| Receiver | Statistical COM and eye with 3-tap FFE, CTLE and 8-tap DFE |

**Typical corner:** 5 dB host loss per side, typical connector, nominal laminate.

**Worst-case corner:** 7 dB host loss per side, connector at its spec limit, Df 0.022, rough copper, worst-case weave skew, and crosstalk raised by 6 dB.

The same method reproduces the behaviour of our earlier 4-layer prototype, which worked at 25 Gb/s but not at 50 Gb/s.
