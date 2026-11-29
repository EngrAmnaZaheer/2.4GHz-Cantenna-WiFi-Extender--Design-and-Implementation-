# 2.4 GHz Aluminum Can Wi-Fi Cantenna

Design, calculation, fabrication, and VNA-based testing of a cylindrical aluminum-can antenna for the 2.4 GHz Wi-Fi band.

This project documents the design, fabrication, and VNA-based testing of a 2.4 GHz aluminum-can Wi-Fi cantenna. It brings together antenna design calculations, circular-waveguide theory, hardware implementation, and RF measurement. Calculated design values and measured VNA results are identified separately throughout the documentation.

## 1. Project overview

This project documents an aluminum-can cantenna using a copper probe connected to the centre pin of a four-hole panel-mount RF connector. The can acts as a circular waveguide, while the probe excites the waveguide's dominant mode.

The intended operating range is **2400–2483.5 MHz**, with a nominal calculation frequency of **2450 MHz**.

## 2. Current prototype dimensions

| Parameter | Value |
|---|---:|
| Can material | Aluminum |
| Can internal diameter (assumed) | 3.4 in (86.36 mm) |
| Can length | 4.5 in (114.30 mm) |
| Feed | Copper probe connected to connector centre pin |
| Connector | Four-hole panel-mount RF connector |
| Nominal design frequency | 2450 MHz |
| Intended band | 2400–2483.5 MHz |

**Important:** The calculations assume 3.4 inches is the *internal* can diameter. If this is the outside diameter, measure the internal diameter and recalculate. Record the copper probe diameter, connector type, wall thickness, and exact feed geometry before treating the design as reproducible.

## 3. Design calculations and formulas

All equations below use GitHub's supported math delimiters: `$$ ... $$` for displayed equations and `$ ... $` for inline equations.

### 3.1 Unit conversion and free-space wavelength

Convert the measured can dimensions to SI units before using the equations:

$$
D_m = D_{in} \\times 0.0254
$$

$$
L_m = L_{in} \\times 0.0254
$$

The free-space wavelength is:

$$
\\lambda_0 = \\frac{c}{f}
$$

where:

- $\\lambda_0$ = free-space wavelength (m)
- $c = 299,792,458\\;\\text{m/s}$ = speed of light in vacuum
- $f$ = operating frequency (Hz)

A first-order quarter-wave probe estimate is:

$$
L_{probe} \\approx \\frac{\\lambda_0}{4} = \\frac{c}{4f}
$$

This is only an initial physical estimate. The optimum probe length depends on probe diameter, connector geometry, waveguide fields, wall thickness, and the actual can. It must be tuned using measurement or full-wave simulation.

### 3.2 Circular-waveguide cutoff frequencies

For an ideal, air-filled circular waveguide of internal diameter $D$, the cutoff frequency of a TE mode is:

$$
f_{c,TE_{mn}} = \\frac{x'_{mn}c}{\\pi D\\sqrt{\\mu_r\\epsilon_r}}
$$

For a TM mode:

$$
f_{c,TM_{mn}} = \\frac{x_{mn}c}{\\pi D\\sqrt{\\mu_r\\epsilon_r}}
$$

For air, $\\mu_r \\approx 1$ and $\\epsilon_r \\approx 1$, so the material factor is approximately one. Here, $x'_{mn}$ is the relevant root of the derivative of the Bessel function and $x_{mn}$ is the relevant root of the Bessel function.

For the dominant TE$_{11}$ mode and the TM$_{01}$ mode:

$$
f_{c,TE_{11}} = \\frac{1.8412c}{\\pi D}
$$

$$
f_{c,TM_{01}} = \\frac{2.4048c}{\\pi D}
$$

The dominant-mode propagation condition is:

$$
f > f_{c,TE_{11}}
$$

To remain below the TM$_{01}$ cutoff in this simplified mode check:

$$
f < f_{c,TM_{01}}
$$

Thus, the idealized single-mode interval considered here is:

$$
f_{c,TE_{11}} < f < f_{c,TM_{01}}
$$

This mode check assumes a uniform, perfectly circular, air-filled guide. A real can, seams, feed probe, connector, and open aperture perturb the fields and can affect measured behaviour.

### 3.3 Guide wavelength

For a propagating waveguide mode, the guide wavelength is:

$$
\\lambda_g = \\frac{\\lambda_0}{\\sqrt{1-(f_c/f)^2}}
$$

where $f_c$ is the cutoff frequency of the mode being considered. For this project, use $f_c = f_{c,TE_{11}}$ when calculating the TE$_{11}$ guide wavelength.

A quarter guide wavelength can be calculated as:

$$
L_{g/4} = \\frac{\\lambda_g}{4}
$$

This value may be used as a rough feed-position reference in a simplified model, but it is **not a universal cantenna feed-position rule**. The correct feed position depends on the field distribution, the closed-end boundary, probe orientation, and the detailed feed structure. Confirm it through simulation or systematic measurement.

### 3.4 Numerical results for the stated prototype

Using $f = 2.450\\;\\text{GHz}$, $D = 0.08636\\;\\text{m}$, and assuming an air-filled guide:

| Quantity | Formula | Approximate result |
|---|---|---:|
| Free-space wavelength | $c/f$ | 122.36 mm |
| Quarter free-space wavelength | $c/(4f)$ | 30.59 mm |
| TE$_{11}$ cutoff | $1.8412c/(\\pi D)$ | 2034.5 MHz |
| TM$_{01}$ cutoff | $2.4048c/(\\pi D)$ | 2657.3 MHz |
| TE$_{11}$ guide wavelength | $\\lambda_0/\\sqrt{1-(f_{c,TE_{11}}/f)^2}$ | 219.6 mm |
| Quarter guide wavelength | $\\lambda_g/4$ | 54.9 mm |
| Can length | measured dimension | 114.30 mm |

At 2450 MHz, the operating frequency is above the calculated TE$_{11}$ cutoff and below the calculated TM$_{01}$ cutoff. This indicates a TE$_{11}$-dominant single-mode interval for an ideal empty circular waveguide, not a guarantee of the real antenna's radiation performance.

The current can length is approximately:

$$
\\frac{L}{\\lambda_g} = \\frac{114.30}{219.6} \\approx 0.52
$$

For comparison, a length of $0.75\\lambda_g$ would be approximately 164.7 mm. This is a comparison value, not a mandatory dimension for every cantenna design.

## 4. S11, reflection coefficient, return loss, and VSWR

The reflection coefficient at the antenna input is:

$$
\\Gamma = \\frac{Z_{in}-Z_0}{Z_{in}+Z_0}
$$

where $Z_{in}$ is the antenna input impedance and $Z_0$ is the VNA/system reference impedance (commonly $50\\;\\Omega$). The magnitude of the reflection coefficient is related to measured $S_{11}$ in dB by:

$$
S_{11, dB} = 20\\log_{10}|\\Gamma|
$$

Therefore:

$$
|\\Gamma| = 10^{S_{11,dB}/20}
$$

The voltage standing-wave ratio is:

$$
VSWR = \\frac{1+|\\Gamma|}{1-|\\Gamma|}
$$

The reflected power fraction and percentage are:

$$
\\frac{P_{reflected}}{P_{incident}} = |\\Gamma|^2 = 10^{S_{11,dB}/10}
$$

$$
P_{reflected}(\\%) = 100 \\times 10^{S_{11,dB}/10}
$$

Return loss is commonly expressed as a positive quantity:

$$
RL = -20\\log_{10}|\\Gamma| = -S_{11,dB}
$$

For example, an $S_{11}$ of -10 dB corresponds to $|\\Gamma| \\approx 0.316$, about 10% reflected power, and VSWR approximately 1.92. A more negative $S_{11}$ indicates a smaller reflected-power fraction at that frequency. It does not, by itself, establish antenna gain or efficiency.

### 4.1 Bandwidth calculations

For a commonly used -10 dB impedance-bandwidth criterion, identify the lower and upper frequencies where the measured $S_{11}$ trace crosses -10 dB:

$$
BW = f_H - f_L
$$

The fractional bandwidth, using the arithmetic centre frequency, is:

$$
FBW(\\%) = \\frac{f_H-f_L}{(f_H+f_L)/2} \\times 100
$$

Antenna bandwidth should be reported only from the measured or simulated frequency sweep. Do not infer it from the can dimensions alone.

## 5. Design interpretation and limitations

- The calculated $\\lambda_0/4 \\approx 30.6\\;\\text{mm}$ is a starting probe-length estimate, not a guaranteed optimum.
- The calculated $\\lambda_g/4 \\approx 54.9\\;\\text{mm}$ is a model-based reference only; verify the feed position experimentally or with a full-wave solver.
- The actual input match depends on probe diameter and length, connector construction, can dimensions, wall thickness, material/coating, and nearby objects.
- A good $S_{11}$ value does not prove high gain, high efficiency, or a useful radiation pattern. Those require additional measurements or simulation.

## 6. Fabrication notes

1. Measure and record the can's **internal** diameter and length.
2. Record can wall thickness and whether the inside is bare aluminum or coated.
3. Mount the four-hole connector firmly; ensure its flange makes reliable electrical contact with the can.
4. Ensure the centre pin/probe is insulated from the can except at its intended feed connection.
5. Start with a probe extending about 30.6 mm from the inner wall, then tune experimentally.
6. Measure the actual probe diameter and connector pin geometry. Do not assume the visible centre pin equals the final exposed probe length.
7. Keep the feed cable routed consistently during all VNA measurements.

## 7. VNA measurement procedure

### Calibration and setup

- Perform a one-port SOL calibration (Open, Short, Load) at the end of the cable that connects to the antenna, so the calibration reference plane is at the antenna feed connection.
- Use the same cable and adapter arrangement after calibration; avoid changing cable position unnecessarily.
- Set the VNA to measure `S11 Log Magnitude`.
- Initial sweep: 2300–2600 MHz.
- Then use a narrower sweep to inspect the complete 2400–2483.5 MHz band and locate the -10 dB crossings.
- Save Touchstone `.s1p` files where possible, along with screenshots and instrument settings.

### What to report

- Resonant frequency (frequency of minimum $S_{11}$)
- $S_{11}$ at 2400 MHz, 2441.75 MHz, 2450 MHz, and 2483.5 MHz
- Contiguous -10 dB bandwidth and whether it covers the intended band
- VSWR at resonance and across the band
- Calibration plane, VNA model, cable/adapters, sweep settings, and measurement date

## 8. Expected targets (not guaranteed results)

| Metric | Practical target |
|---|---:|
| Coverage | 2400–2483.5 MHz |
| $S_{11}$ | ≤ -10 dB throughout intended band |
| $S_{11}$ at resonance | Aim for -15 to -20 dB, if achievable |
| VSWR | Below 2 across intended band |

These are engineering goals only. Do not publish them as measured results until supported by VNA data.

## 9. Repository contents

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── calculations/
│   └── cantenna_calculator.py
├── measurements/
│   └── vna_measurements_template.csv
└── docs/
    └── measurement_checklist.md
```

## 10. Run the calculator

Requires Python 3.8+ and no third-party packages.

```bash
python calculations/cantenna_calculator.py
```

Override the defaults:

```bash
python calculations/cantenna_calculator.py --diameter-in 3.4 --length-in 4.5 --frequency-mhz 2450
```

## 11. Information to add for a reproducible design

- Actual internal can diameter
- Copper probe diameter and exposed length
- Connector make/model and pin geometry
- Can wall thickness and internal surface condition
- VNA model and calibration method/reference plane
- Measured $S_{11}$ sweep and `.s1p` file
- Photographs of the assembled feed and antenna

## 12. Safety and regulatory note

This is a receive/transmit antenna project. Use only equipment and transmit power permitted by local radio regulations. Do not connect the antenna to a transmitter until the feed and connector are inspected and the system is operated within applicable rules.

## References

- *Wireless Networking in the Developing World*: https://wndw.net/
- Circular-waveguide cutoff and guide-wavelength equations: standard electromagnetic waveguide theory.
- Validate dimensions against the actual can and connector; online cantenna calculators may use different assumptions and definitions.

---

## Author

**Engr. Amna Zaheer**
