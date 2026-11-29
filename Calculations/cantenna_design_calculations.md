# 2.4 GHz Aluminum Can Wi-Fi Cantenna — Design Calculations

**Author:** Engr. Amna Zaheer  
**Nominal design frequency:** 2450 MHz  
**Intended operating band:** 2400–2483.5 MHz

## 1. Design parameters and assumptions

The calculations below are based on the stated prototype dimensions and an ideal, air-filled circular waveguide approximation.

| Parameter | Symbol | Value |
|---|---:|---:|
| Nominal design frequency | $f$ | 2450 MHz |
| Intended Wi-Fi band | — | 2400–2483.5 MHz |
| Can internal diameter (assumed) | $D$ | 3.4 in = 86.36 mm |
| Can length | $L$ | 4.5 in = 114.30 mm |
| Can material | — | Aluminum |
| Feed element | — | Copper probe connected to connector centre pin |
| Connector | — | Four-hole panel-mount RF connector |
| Relative permittivity inside guide | $\epsilon_r$ | Approximately 1 (air) |
| Relative permeability inside guide | $\mu_r$ | Approximately 1 (air) |
| Speed of light | $c$ | 299,792,458 m/s |

**Dimensional assumption:** The 3.4-inch diameter is treated as the *internal diameter*. If this is the outside diameter, measure the actual internal diameter and repeat the calculations. The probe diameter, exposed probe length, connector geometry, can wall thickness, and exact feed position should also be measured for a reproducible design.

## 2. Unit conversion

Convert the dimensions from inches to metres or millimetres before using the electromagnetic equations.

$$
D = 3.4 \times 25.4 = 86.36\;\text{mm} = 0.08636\;\text{m}
$$

$$
L = 4.5 \times 25.4 = 114.30\;\text{mm} = 0.11430\;\text{m}
$$

Convert the nominal frequency to hertz:

$$
f = 2450\;\text{MHz} = 2.450 \times 10^9\;\text{Hz}
$$

## 3. Free-space wavelength

The free-space wavelength is calculated using:

$$
\lambda_0 = \frac{c}{f}
$$

Substituting the design frequency:

$$
\lambda_0 = \frac{299,792,458}{2.450 \times 10^9}
$$

$$
\boxed{\lambda_0 \approx 0.12236\;\text{m} = 122.36\;\text{mm}}
$$

### 3.1 Quarter-wavelength probe estimate

A first-order quarter-wavelength estimate is:

$$
L_{probe,initial} = \frac{\lambda_0}{4} = \frac{c}{4f}
$$

$$
L_{probe,initial} = \frac{122.36}{4}
$$

$$
\boxed{L_{probe,initial} \approx 30.59\;\text{mm}}
$$

This is an initial physical estimate only. The optimum exposed probe length depends on probe diameter, connector construction, feed location, can geometry, and electromagnetic coupling. Final tuning should be performed using full-wave simulation or VNA measurements.

## 4. Circular-waveguide cutoff frequencies

A cylindrical metal can can be approximated as a circular waveguide. For an ideal, air-filled circular waveguide, the cutoff frequency for a transverse-electric (TE) mode is:

$$
f_{c,TE_{mn}} = \frac{x'_{mn}c}{\pi D\sqrt{\mu_r\epsilon_r}}
$$

For a transverse-magnetic (TM) mode:

$$
f_{c,TM_{mn}} = \frac{x_{mn}c}{\pi D\sqrt{\mu_r\epsilon_r}}
$$

For air, $\mu_r \approx 1$ and $\epsilon_r \approx 1$. Therefore, the material factor is approximately one. The relevant roots for the modes considered here are:

- TE$_{11}$: $x'_{11} = 1.8412$
- TM$_{01}$: $x_{01} = 2.4048$

### 4.1 Dominant TE$_{11}$ mode cutoff

$$
f_{c,TE_{11}} = \frac{1.8412c}{\pi D}
$$

Substitute $c = 299,792,458\;\text{m/s}$ and $D = 0.08636\;\text{m}$:

$$
f_{c,TE_{11}} = \frac{1.8412 \times 299,792,458}{\pi \times 0.08636}
$$

$$
\boxed{f_{c,TE_{11}} \approx 2.0345\;\text{GHz} = 2034.5\;\text{MHz}}
$$

### 4.2 TM$_{01}$ mode cutoff

$$
f_{c,TM_{01}} = \frac{2.4048c}{\pi D}
$$

$$
f_{c,TM_{01}} = \frac{2.4048 \times 299,792,458}{\pi \times 0.08636}
$$

$$
\boxed{f_{c,TM_{01}} \approx 2.6573\;\text{GHz} = 2657.3\;\text{MHz}}
$$

### 4.3 Mode operation check

For propagation of the TE$_{11}$ mode:

$$
f > f_{c,TE_{11}}
$$

For operation below the TM$_{01}$ cutoff in this simplified mode check:

$$
f < f_{c,TM_{01}}
$$

The resulting idealized single-mode interval is:

$$
2034.5\;\text{MHz} < f < 2657.3\;\text{MHz}
$$

Since the nominal frequency of 2450 MHz lies inside this interval, the ideal empty circular-waveguide approximation supports TE$_{11}$ propagation while the TM$_{01}$ mode remains below cutoff. This is a theoretical mode check, not a guarantee of the fabricated antenna's impedance match, gain, efficiency, or radiation pattern.

## 5. TE$_{11}$ guide wavelength

The guide wavelength for a propagating waveguide mode is:

$$
\lambda_g = \frac{\lambda_0}{\sqrt{1-(f_c/f)^2}}
$$

For the TE$_{11}$ mode, use $f_c = f_{c,TE_{11}}$:

$$
\lambda_g = \frac{122.36}{\sqrt{1-(2034.5/2450)^2}}
$$

$$
\boxed{\lambda_g \approx 219.62\;\text{mm}}
$$

A quarter of this guide wavelength is:

$$
\frac{\lambda_g}{4} = \frac{219.62}{4}
$$

$$
\boxed{\frac{\lambda_g}{4} \approx 54.91\;\text{mm}}
$$

**Important:** $\lambda_g/4$ is a calculated waveguide reference quantity. It is not a universal probe length or a prescribed distance for positioning the feed from the closed end. The correct feed position must be selected for the actual geometry and verified by simulation or measurement.

## 6. Can length in guide wavelengths

The can length is $L = 114.30\;\text{mm}$ and the calculated TE$_{11}$ guide wavelength is approximately $219.62\;\text{mm}$.

$$
\frac{L}{\lambda_g} = \frac{114.30}{219.62}
$$

$$
\boxed{\frac{L}{\lambda_g} \approx 0.520}
$$

For comparison only:

$$
0.75\lambda_g = 0.75 \times 219.62 \approx 164.72\;\text{mm}
$$

The 0.75$\lambda_g$ value is not a required can length; it is included as a reference for comparing the prototype length with the guide wavelength.

## 7. Summary of calculated design values

| Quantity | Calculation | Result |
|---|---|---:|
| Internal diameter (assumed) | $3.4 \times 25.4$ | 86.36 mm |
| Can length | $4.5 \times 25.4$ | 114.30 mm |
| Free-space wavelength | $c/f$ | 122.36 mm |
| Quarter free-space wavelength | $\lambda_0/4$ | 30.59 mm |
| TE$_{11}$ cutoff frequency | $1.8412c/(\pi D)$ | 2034.5 MHz |
| TM$_{01}$ cutoff frequency | $2.4048c/(\pi D)$ | 2657.3 MHz |
| TE$_{11}$ guide wavelength | $\lambda_0/\sqrt{1-(f_c/f)^2}$ | 219.62 mm |
| Quarter guide wavelength | $\lambda_g/4$ | 54.91 mm |
| Can length in guide wavelengths | $L/\lambda_g$ | 0.520 $\lambda_g$ |
| Reference length | $0.75\lambda_g$ | 164.72 mm |

## 8. S11 and reflection coefficient

The input reflection coefficient for a real reference impedance is:

$$
\Gamma = \frac{Z_{in}-Z_0}{Z_{in}+Z_0}
$$

where:

- $Z_{in}$ is the antenna input impedance.
- $Z_0$ is the VNA reference impedance, commonly $50\;\Omega$.
- $\Gamma$ is the complex voltage reflection coefficient.

The magnitude of the reflection coefficient is related to measured S11 in decibels by:

$$
S_{11,dB} = 20\log_{10}|\Gamma|
$$

Rearranging:

$$
|\Gamma| = 10^{S_{11,dB}/20}
$$

### 8.1 VSWR

The voltage standing-wave ratio is:

$$
VSWR = \frac{1+|\Gamma|}{1-|\Gamma|}
$$

### 8.2 Reflected power

The fraction of incident power reflected at the input is calculated from the measured S11 value:

$$
\frac{P_{\mathrm{reflected}}}{P_{\mathrm{incident}}} = |\Gamma|^2 = 10^{S_{11,\mathrm{dB}}/10}
$$

The reflected power as a percentage of incident power is:

$$
\boxed{P_{\mathrm{reflected}}(\%) = 100 \times 10^{S_{11,\mathrm{dB}}/10}}
$$

Here, $P_{\mathrm{reflected}}$ is the reflected power and $P_{\mathrm{incident}}$ is the power delivered toward the antenna.

### 8.3 Return loss

Return loss is normally expressed as a positive value:

$$
RL = -20\log_{10}|\Gamma| = -S_{11,dB}
$$

### 8.4 Example at an S11 value of -10 dB

$$
|\Gamma| = 10^{-10/20} \approx 0.3162
$$

$$
VSWR = \frac{1+0.3162}{1-0.3162} \approx 1.92
$$

$$
P_{\mathrm{reflected}}(\%) = 100 \times 10^{-10/10} = 10\%
$$

Therefore, an S11 value of -10 dB corresponds to approximately 10% reflected power and a VSWR of 1.92. A more negative S11 indicates a smaller reflected-power fraction at that frequency. S11 alone does not establish antenna gain, radiation efficiency, or radiation-pattern quality.

## 9. Impedance bandwidth and fractional bandwidth

For a commonly used -10 dB impedance-bandwidth criterion, determine the lower and upper frequencies at which the measured or simulated S11 trace crosses -10 dB. Denote these frequencies by $f_L$ and $f_H$.

The absolute bandwidth is:

$$
BW = f_H - f_L
$$

The arithmetic centre frequency is:

$$
f_c = \frac{f_H+f_L}{2}
$$

The fractional bandwidth (FBW) is the impedance bandwidth expressed as a percentage of the centre frequency:

$$
\boxed{\mathrm{FBW}(\%) = \frac{f_H-f_L}{f_{\mathrm{center}}} \times 100}
$$

where the centre frequency is:

$$
 f_{\mathrm{center}} = \frac{f_H+f_L}{2}
$$

Therefore, the complete FBW calculation is:

$$
\boxed{\mathrm{FBW}(\%) = \frac{f_H-f_L}{(f_H+f_L)/2} \times 100}
$$

Here, $f_L$ is the lower -10 dB cutoff frequency and $f_H$ is the upper -10 dB cutoff frequency, read from the measured or simulated S11 curve. Use the actual VNA or simulation trace to determine these two frequencies. A numerical FBW cannot be calculated unless both $f_L$ and $f_H$ are known; it cannot be established from the can dimensions or cutoff-frequency calculation alone.

## 10. Measurement and interpretation notes

1. Measure the can's internal diameter; do not substitute the outside diameter in the waveguide equations.
2. Record the can length, wall thickness, probe diameter, exposed probe length, connector type, and feed position.
3. Perform a one-port SOL calibration at the end of the cable or adapter that connects to the antenna, placing the calibration reference plane at the antenna feed connection.
4. Measure S11 across the intended 2400–2483.5 MHz band. A wider initial sweep, such as 2300–2600 MHz, can help locate resonance and inspect nearby behaviour.
5. Record the resonant frequency, S11 at selected frequencies, -10 dB bandwidth, and corresponding VSWR.
6. Save the VNA model, calibration details, sweep settings, measurement date, screenshots, and Touchstone `.s1p` data where available.
7. Identify calculated values, simulated results, and measured results separately in the project documentation. Do not present design targets or illustrative values as experimental measurements.

## 11. Engineering limitations

- The calculations assume a perfectly circular, uniform, air-filled waveguide. A real aluminum can, its seams, coating, open aperture, connector, and feed probe perturb the electromagnetic fields.
- The 30.59 mm quarter-wave value is only an initial probe-length estimate. It is not a guaranteed optimum.
- The 54.91 mm quarter-guide-wavelength value is not a prescribed feed position.
- The calculated cutoff frequencies describe ideal waveguide mode propagation; they do not predict the antenna's S11, gain, efficiency, or radiation pattern.
- Final performance must be established using measured VNA data and, where available, full-wave electromagnetic simulation and radiation-pattern testing.

---

**Prepared by: Engr. Amna Zaheer**