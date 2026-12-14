# AM-AFM: Insight

**Understanding Cantilever Mechanics and Imaging Artifacts in Atomic Force Microscopy**

**Institution:** University of Southern California

**Project:** MASC 534 Fall 2026

**Authors:** Kyle Wang, Rhtu Ganesh, Sterling Rawls, Zhangqing Fei

## Abstract

Atomic Force Microscopy (AFM) is a widely used scanning probe microscopy technique for characterizing surface topography and nanoscale material properties. However, the quality and reliability of AFM measurements depend strongly on the mechanical properties and geometry of the cantilever and tip, as well as the interactions between the probe and the sample. Improper tip conditions, including tip contamination, tip damage, and multiple tip apices, can introduce imaging artifacts that lead to incorrect interpretations of surface morphology.

This project presents an interactive educational tool designed to explain the physical principles underlying Amplitude Modulation Atomic Force Microscopy (AM-AFM), with particular emphasis on cantilever mechanics, probe selection, and common tip-related imaging artifacts. The application allows users to explore how cantilever geometry and material properties influence the spring constant (k) and resonance frequency (f). It also provides visualizations of common AFM imaging artifacts, including blunt or contaminated tips, double-tip imaging, and sample contamination. Our primary goal is to connect the underlying physical principles of AFM with experimental observations. By allowing users to adjust physical parameters and observe their effects, the application aims to help first time AFM users understand how probe characteristics influence AFM measurements, and how common artifacts can be recognized and avoided.

## 1. Introduction

### 1.1. Principles

Atomic Force Microscopy is a scanning probe technique in which a sharp tip attached to a flexible microcantilever interacts with a sample surface. As the tip scans across the sample, changes in tip-sample interactions produce measurable changes in its oscillation. Depending on the operating mode, AFM can measure the cantilever's oscillation amplitude, phase, and resonance frequency. In this project, we focus on tapping-mode AFM, also known as Amplitude Modulation AFM (AM-AFM).

Three commonly used operating modes are:

- Contact mode: The tip remains in continuous contact with the sample surface. The cantilever deflection is used to monitor tip-sample forces.

- Tapping mode (AM-AFM): The cantilever oscillates near its resonance frequency, and its amplitude is used as the feedback signal.

- Non-contact mode: The tip oscillates above the surface and interacts primarily through attractive forces.

### 1.2. Amplitude Modulation AFM

In AM-AFM, the cantilever is externally excited near its first flexural resonance frequency. The oscillation amplitude is typically on the order of tens of nanometers, depending on the probe conditions.

When the tip approaches the sample, tip-sample interactions change the cantilever's oscillatory motion. The microscope uses an amplitude setpoint and a feedback controller to adjust the vertical position of the sample or cantilever. The feedback system attempts to maintain the selected amplitude as the tip scans across the surface.

![AM-AFM feedback system](images/afm-feedback-system.png)

*Fig 1: AM-AFM feedback system*

### 1.3. Cantilever Mechanics and Spring Constant

The cantilever is commonly approximated as a rectangular elastic beam. Its spring constant describes its resistance to bending. For a rectangular cantilever we use Equation (1) for approximation:

$$
k=\frac{Ywt^3}{4L^3}
$$

where:

- (k) = spring constant (N/m).

- (Y) = Young's modulus of the cantilever material (Pa).

- (w) = cantilever width (m).

- (t) = cantilever thickness (m).

- (L) = cantilever length (m).

Equation (1): assumes a uniform rectangular beam, linear elastic behavior, small deflections, and an idealized clamped-free boundary condition.

The relationship shows that the spring constant depends strongly on cantilever geometry:

- Increasing Young's modulus increases stiffness.

- Increasing width increases stiffness linearly.

- Increasing thickness increases stiffness cubically.

- Increasing length decreases stiffness cubically.

This explains why relatively small changes in cantilever thickness or length can significantly affect its mechanical response. The cantilever's restoring force can be approximated using Hooke's law:

$$
F=k\delta
$$

A cantilever with a smaller spring constant undergoes a larger deflection under the same applied force. This can improve sensitivity to small forces, although it can also cause the system to be more vulnerable to noise. Generally, compliant cantilevers are useful for low-force measurements, while stiffer cantilevers are commonly used in tapping-mode. This effect can be simulated when you choose the “cantilever type” using our tool.

### 1.4. Cantilever Resonance Frequency

The resonance frequency is another important parameter determining the dynamic response of the cantilever.

For a uniform rectangular cantilever, the first flexural resonance frequency can be approximated by equation (2):

$$
f_0=0.1615\frac{t}{L^2}\sqrt{\frac{Y}{\rho}}
$$

where:

- (f_0) = first flexural resonance frequency (Hz).

- (t) = cantilever thickness (m).

- (L) = cantilever length (m).

- (Y) = Young's modulus (Pa).

- (\rho) = material density (kg/m³).

The equation demonstrates that resonance frequency increases with thickness and Young's modulus and decreases with increasing cantilever length.

### 1.5. Tip–Sample Interactions

The application models attractive van der Waals interactions by approximating the AFM tip as a cone above a flat surface. The implemented force expression is

$$
F_{\mathrm{vdW}}=-\frac{A_H}{6}\frac{\tan^2(\alpha/2)}{Z+Z_0}
$$

Here, $A_H$ is the Hamaker constant in joules, $\alpha$ is the full tip opening angle, $Z$ is the tip–sample separation in metres, and $Z_0=0.3$ nm is a fixed distance offset used in the implementation. The negative sign indicates attraction. Users can adjust the Hamaker constant, opening angle, and separation to observe their effects on the predicted force. Attraction becomes stronger as separation decreases or the Hamaker constant increases. This simplified model excludes short-range repulsion, electrostatic forces, and capillary adhesion.

### 1.6. Common AFM Imaging Artifacts

The geometry and condition of the AFM tip strongly influence the resulting image. Since the tip physically interacts with the sample, an imperfect or contaminated tip can produce features that do not accurately represent the actual sample morphology.

The application includes a published case study of adhesion-related imaging artifacts in aramid fibres. This contact-mode AFM study illustrates how adhesion and lateral friction can influence apparent surface height. Users compare published observations for scan directions parallel and perpendicular to the cantilever’s long axis. The comparison demonstrates how changing scan orientation can help identify friction-related contributions to the height signal. This section presents published experimental evidence rather than a numerical adhesion simulation.

As background theory, the attractive capillary-force magnitude for an ideal spherical tip above a flat surface can be approximated as

$$
\lvert F_{\mathrm{cap}}\rvert\approx4\pi\gamma R\cos\theta
$$

Here, $\gamma$ is the liquid–vapour surface tension, $R$ is the tip radius, and $\theta$ is the wetting contact angle, distinct from the scan orientation. This simplified approximation assumes equal wetting contact angles and a small meniscus filling angle. The application does not calculate this force.

## 2. Methods

The AM-AFM Insight is an interactive educational application designed for students and researchers who want to understand the physical principles behind AFM probe selection, tip–sample interactions, and AFM imaging artifacts. Its main functions are:

1. Calculate cantilever spring constants based on geometry and material properties.

2. Calculate cantilever resonance frequencies.

3. Demonstrate how changing cantilever dimensions affects mechanical properties.

4. Compare different cantilever materials.

5. Illustrate common AFM tip-related and sample-related imaging artifacts.

AM-AFM Insight is an interactive educational application built using HTML, CSS, and JavaScript, with a Python launcher for local access. It combines cantilever calculations, force–deflection plots, a simplified van der Waals interaction model, imaging-artifact demonstrations, an interactive instrument diagram, and a published case study. Users explore the physical relationships through sliders, material-selection controls, and visual comparisons.

Users can adjust cantilever length from 50–300 µm, width from 10–60 µm, and thickness from 0.5–5 µm. Three material options are provided: silicon, silicon nitride, and PDMS. Their implemented properties are listed below. Changes to the cantilever settings take effect when the user selects “Apply cantilever settings.”

| Materials | Young’s modulus used | Density used |
| --- | --- | --- |
| Silicon | 130 GPa | 2329 kg/m³ |
| Silicon nitride | Adjustable: 140–310 GPa; default: 200 GPa | 3170 kg/m³ |
| PDMS | 0.002 GPa | 1030 kg/m³ |

These are educational model inputs rather than universal material constants. PDMS is included to illustrate the response of a much softer material and is not recommended here as a conventional high-frequency AFM cantilever material.

Young's modulus is dependent on composition and fabrication conditions. The selected value should therefore be treated as an input rather than a universal material constant.

### 2.1 Application Outputs

The application calculates cantilever spring constant and fundamental resonance frequency from the selected geometry and material properties. Two plots display stiffness and resonance frequency as functions of thickness, with the selected operating point marked in red. A separate Hooke’s law section calculates force magnitude for an adjustable deflection and plots the linear force–deflection relationship. The van der Waals section displays the predicted attractive force as a function of separation. Educational explanations accompany these outputs to support their physical interpretation.

The application also provides visual demonstrations of the selected AFM imaging artifacts.

The different imaging artifacts are listed, along with the causes and visual impact they have on AFM images:

**Blunt tip artifacting:** This is caused by a worn-out AFM tip that no longer is able to provide the necessary resolution for precise imaging due to a wider surface area at the tip. This causes features identified by the AFM to become blurred and wider, leading to a less precise and reliable image. Because of this, feature sizes can become overestimated and overall lead to a loss of accuracy and precision. The factor that affects this type of artifact is tip wear percentage. The tip is represented by a symmetrical parabola and has a tip radius represented by the equation $R=70(S/100)\,\mathrm{nm}$. With S the tip wear percentage, the overall radius of the simulated tip radius can be adjusted, with a maximum radius of 70nm at 100% tip wear and an ideal tip point at 0%. The effect of this tip radius is reflected in the outputted image

![Illustration of tip wear and feature broadening](images/tip-wear.png)

*Fig 2. Graphical Representation of Tip Wear Impact [ChatGPT 6.2]*

**Dirty tip artifacting:** This is caused by a tip that was not properly cleaned, resulting in foreign contaminants being smeared onto the sample surface. This is typically identified in an AFM image by directional smearing or black spots (not imaged in the simulator). Our simulator demonstrates this by distorting the tip shape to simulate tip contamination. The tip is distorted by rotating the coordinate system 45° and applying a scaling factors $a=\frac{x+y}{\sqrt{2}}$ and $b=\frac{x-y}{\sqrt{2}}$. These scaling factors are then applied to the tip geometry$z_{\mathrm{tip}}=\frac{a^2+6.25b^2}{2R}$, with 6.25 being an arbitrary scaling factor that determines how distorted the contaminated tip is. The narrow direction of the tip is calculated with $R_b=\frac{R}{6.25}$. Altering the tip contamination percentage doesn’t change the distortion ratio of the tip nor does it change the 45° rotation but changes the effective radius of the tip, keeping the directional smearing in the same direction.

![Symmetric and asymmetric tip height contours](images/tip-contamination.png)

*Fig 3. Graphical Representation of Tip Contamination [ChatGPT 6.2]*

**Streaking and Loose Debris:** Streaking is an AFM artifact that can come from a wide variety of causes, including an incompatible cantilever, mechanical vibrations, or surface contamination. Loose debris is also a potential cause of streaking and can cause different types of streaking. Typical streaking can be identified by long distortions that seem like something is being dragged along the sample surface, which loose debris will typically leave a somewhat consistent trail as the debris is being dragged by the AFM tip. The streaks are created using 3 steps. The first step is using a Gaussian distribution to identify which scan rows will have the contamination after the movement sliders (identified by y and x) are accounted for, which is represented by the equation $G(y)=\exp\left[-\frac{(y-y_0)^2}{2(0.045)^2}\right]$. The second step is using a cosine function to create the repeated distortion pattern typically seen in streaking. This is equation is represented a$C(y)=\cos\left(\frac{2\pi(y-y_0)}{0.028}\right)$, creating a repeated wavelength pattern of distortion. The third step represents the decay of the streaking distortion that occurs as the AFM tip moves away from the source of the distortion. This decay is represented by an exponential decay function $D(x)=\exp\left(-\frac{x-x_0}{0.24}\right)$. The three parts are combined into a final function to calculate the overall height of the distortion from the sample’s surface:$\Delta h=6IG(y)C(y)D(x)$, with I being the adjustable intensity parameter represented as a decimal and 6 nm being the maximum height of distortion.

A similar approach is done for the loose debris simulator except the cosine function is removed, as loose debris streaking does not showcase a characteristic waveform pattern of distortion.

**Double tip artifacting:**Double tip artifacting occurs when a single AFM tip is chipped and unintentionally creates a second tip in contact with the sample, resulting in an additional feature being recorded, even if it may not physically exist or is a continuation of another feature. The double tip simulator functions by creating two identical parabolas, one being the parent tip and the other being the second tip. The second tip is offset using the function $N_{\mathrm{shift}}=\frac{d}{5}$, with d representing the adjustable spacing between the parent and second tip, and each pixel covering 5 nm of space. The impact of the second tip is then calculated using the factor c calculated as $c=h_{\max}(1-I)$, with hmax being the height recorded by the parent tip and I being the adjustable intensity factor.

![Illustration of duplicated features from a double tip](images/double-tip.png)

*Fig 4. Graphical Representation of a Double Tip [ChatGPT 6.2]*

The outputs are intended to connect changes in the input parameters with their physical consequences.

Suggested user workflow is:

1. Select or adjust cantilever dimensions.

2. Choose a cantilever material.

3. Observe the calculated spring constant and resonance frequency.

4. Modify one parameter at a time to understand its influence on cantilever mechanics.

5. Examine the corresponding explanations of cantilever stiffness and measurement sensitivity.

6. Open the imaging artifact demonstrations.

7. Compare the idealized surface image with the distorted image produced by the selected artifact.

## 3. Results:

For the default silicon cantilever, the application uses a length of 125 µm, width of 30 µm, thickness of 2 µm, Young’s modulus of 130 GPa, and density of 2329 kg/m³. Independent evaluation of the implemented equations predicts a spring constant of 3.994 N/m and a fundamental resonance frequency of 154.44 kHz. At the default deflection of 2 nm, Hooke’s law gives a force magnitude of 7.9872 nN.

Changing one geometric parameter at a time gives the analytical predictions below for the default silicon cantilever..

| Cantilever Configuration | Predicted stiffness (N/m) | Predicted resonance frequency (kHz) |
| --- | --- | --- |
| Default settings | 3.994 | 154.44 |
| Thickness increased to 4 µm | 31.949 | 308.89 |
| Length increased to 250 µm | 0.499 | 38.61 |
| Width increased to 60 µm | 7.987 | 154.44 |

Doubling thickness increases stiffness eightfold and doubles resonance frequency. Doubling length reduces stiffness to one-eighth and resonance frequency to one-quarter. Doubling width doubles stiffness while leaving resonance frequency unchanged within the ideal beam approximation. These dependencies explain the cubic stiffness curve and linear resonance-frequency curve plotted against thickness.

For the default van der Waals inputs—Hamaker constant $1.0\times10^{-19}$ J, full opening angle 40°, and separation 1 nm the implemented equation predicts an attractive force of approximately −0.00170 nN. This result illustrates the simplified conical-tip interaction model rather than the total force experienced during tapping-mode imaging.

Checks using a synthetic isolated feature confirmed that zero tip wear preserves the input surface, while an increased tip radius broadens features. The dirty-tip model produces a direction-dependent footprint, and the double-tip model generates a displaced copy at full intensity. The streaking and loose-debris models modify recorded heights, with the loose-debris model also introducing skipped readings. These checks verify model behaviour rather than agreement with experimental measurements.

## 4. Discussion: Limitations and Future Improvements

AFM is one of several techniques used to characterize nanoscale surface structures. Compared to other techniques such as Scanning Electron Microscopy (SEM) and Transmission Electron Microscopy (TEM), AFM is particularly useful when nanoscale topography and local surface properties are important. Although the application provides a useful introduction to AFM mechanics, several limitations exist.

For instance, the spring constant and resonance frequency calculations assume a uniform rectangular cantilever with idealized boundary conditions. Real AFM probes may have complex geometries, coatings, and nonuniform thicknesses. These characteristics can affect their actual mechanical properties. Real tip-sample interactions also involve multiple contributions, including van der Waals forces, electrostatic interactions, adhesion (especially when the sample is not fully dry/contaminated with small particles), and short-range repulsive interactions. The simplified van der Waals expression does not describe all of these effects. The imaging artifact demonstrations are educational representations of common AFM problems. They do not necessarily reproduce the complete three-dimensional tip–sample interaction or quantitatively reconstruct a real AFM image.

In the supplied mechanics module, tapping-mode operation is explained conceptually; the coupled cantilever dynamics and amplitude-feedback response are not numerically simulated. The stiffness classifications are educational guidelines rather than universal boundaries between AFM operating modes. The van der Waals model also uses a fixed distance offset and neglects repulsion and other interactions, limiting its interpretation near contact.

For future Improvements, we aim to build a better platform with improved material database, and include additional experimentally reported material systems. To allow more realistic simulation, we can incorporate thermal noise and detector noise factors into the calculation. These improvements would definitely help transform the application from an introductory educational tool into a more comprehensive computational platform for understanding AFM measurements.

## 5. References

[1]J. I. Paredes, A. Martínez-Alonso, and J. M. D. Tascón, “Adhesion artefacts in atomic force microscopy imaging,” Journal of Microscopy, vol. 200, no. 2, pp. 109–113, 2000. https://doi.org/10.1046/j.1365-2818.2000.00755.x

[2] J. S. Villarrubia, “Algorithms for scanned probe microscope image simulation, surface reconstruction, and tip estimation,” Journal of Research of the National Institute of Standards and Technology, vol. 102, no. 4, pp. 425–454, 1997.

[3] Y.-F. Wang, J. Kilpatrick, S. Jarvis, F. Boland, A. Kokaram, and D. Corrigan, “Double-tip artefact removal from atomic force microscopy images,” IEEE Transactions on Image Processing, vol. 25, no. 6, pp. 2774–2788, 2016. https://doi.org/10.1109/TIP.2016.2532239

## 6.Members contribution

Zhangqing Fei: Code, Walk through Video, README document writing

Kyle Wang: coded artifact simulator section, wrote README section about artifact simulator

Sterling Rawls: coded AM-AFM Interactive system diagram, paper research, edited walkthrough video, compiled group code components.

Rhtu Ganesh: Code,README document writing
