# Electroweak research

A proton-rich nucleus can reach the same daughter state in two ways. It can emit a positron, or it can capture one of the atom’s electrons. The weak interaction governs both processes. If it has a small scalar or tensor component, the balance between them shifts. The energies of the emitted positrons carry a second signature of the same physics.

We look for both signatures at the Hebrew University of Jerusalem, in collaboration with the Soreq Nuclear Research Center. Our experimental program is called **SPECTER** (SPECtra and Tests of Electroweak Ratios).

[What is physics beyond the Standard Model?](/explainers/beyond-the-standard-model/)

## What can a nuclear decay tell us about heavy particles?

In the Standard Model, the charged weak current has a specific combination of vector and axial-vector couplings, known as $V-A$. Other interactions are possible. A heavy particle that couples to quarks and leptons could, for example, induce a small scalar or tensor contribution to nuclear beta decay. Its effect would be observable at decay energies far below the energy needed to produce the particle itself.

We search for these contributions through the **Fierz interference term**, $b$. In an allowed decay, interference with the Standard Model amplitude changes the energy spectrum by a factor

$$
1 \pm b\,\frac{m_e}{E},
$$

where $E$ is the total energy of the electron or positron, in units with $c=1$. We use the upper sign for electron emission and the lower sign for positron emission. The distortion is largest at low energy and survives averaging over emission directions. We can therefore measure it with an unpolarized source, without detecting the neutrino or the recoiling nucleus.

The Standard Model predicts $b=0$ at leading order. For scalar and tensor interactions that couple to left-handed neutrinos, $b$ depends **linearly** on the new couplings. This makes it particularly sensitive to a weak contribution. The choice of nucleus tells us which coupling we are testing. A pure Gamow–Teller transition probes the tensor interaction, while a transition with both Fermi and Gamow–Teller amplitudes probes a combination of scalar and tensor interactions.

## Counting electron captures and positrons

Our first measurement compares the rates of electron capture and positron emission to the same excited state. The leading nuclear matrix element cancels in their ratio, $R=\lambda_{\rm EC}/\lambda_{\beta^+}$. The interference enters the two rates with opposite signs, so their fractional shifts add in the ratio. In the leading allowed approximation, treating the captured electron as nonrelativistic,

$$
\frac{R}{R_0} \simeq 1+b\left(1+\left\langle\frac{m_e}{E}\right\rangle_{\beta^+}\right),
$$

where $R_0$ is the Standard Model prediction and the average is over the positron spectrum. For some low-endpoint transitions, the factor multiplying $b$ is about 1.7. Predicting $R_0$ at the precision we need requires bound-electron wave functions at the nucleus, atomic exchange and overlap corrections, and an assessment of residual nuclear effects.

**How do we count a capture when there is no positron?** We choose a daughter state that emits a characteristic gamma ray. That photon tags decays through either branch. Plastic scintillators surrounding a thin source detect the positron, and germanium detectors record the daughter gamma ray and the 511 keV photons from positron annihilation.

The annihilation photons give us a sample of known positron events. The fraction of those events that also fire the scintillator measures its positron efficiency. We use that efficiency to determine the positron fraction $f$ among decays tagged by the daughter gamma ray. The capture-to-positron ratio is then $(1-f)/f$. In this coincidence measurement, the source activity and absolute photon efficiencies cancel to leading order.

Our first setup measures capture ratios at about the one-percent level. The dedicated station targets a relative precision of 0.2–0.3% on the positron fraction. For transitions with a substantial capture branch, that corresponds to an uncertainty of a few times $10^{-3}$ on $b$. We are particularly interested in nuclei for which older capture measurements disagree with calculations.

## Measuring the beta spectrum

Our second measurement asks how often a decay produces an electron or positron of a given energy. The source sits in vacuum between two facing, cryogenic lithium-drifted silicon detectors, Si(Li), which together cover nearly the full solid angle. An electron that backscatters out of one detector can enter the other. Adding the two signals recovers energy that would otherwise move the event into the low-energy part of the spectrum, precisely where the Fierz signal is largest. Germanium detectors tag annihilation photons and help identify individual decay branches. In commissioning measurements with a long-lived source, the measured spectrum agreed with the calculation at the percent level.

The challenge is to distinguish a Fierz distortion from the energy dependence already present in the Standard Model. In an allowed decay, for example, weak magnetism introduces a slope that can mimic part of the signal over a limited energy interval. For selected nuclei, electromagnetic transition widths or magnetic moments constrain this correction through the conserved vector current relation.

We also study **unique first-forbidden decays**, in which the nuclear spin changes by two units and the parity changes. A single nuclear matrix element sets the leading normalization, while the electron and neutrino momenta determine the leading spectral shape. This gives us another way to look for tensor interactions. Comparing light and heavy nuclei also tests our treatment of the Coulomb field, which distorts the electron or positron wave function more strongly as the daughter charge increases. [Our paper on unique first-forbidden spectra](https://doi.org/10.1016/j.physletb.2017.02.023)

## Sources and theory

Long-lived commercial isotopes let us collect data with the same source for months. For nuclei that decay in seconds or minutes, we use the SARAF accelerator at Soreq. A heated production target releases the activity, and an evacuated line transports gaseous species to the experiment before an appreciable fraction decays. For solid sources, we deposit the activity in a thin layer between Kapton foils a few micrometers thick to limit energy loss before the beta particle reaches a detector.

We work with Ayala Glick-Magid on the calculations that connect both measurements to the underlying couplings. For electron capture, an important part of that work is improving the atomic prediction for each occupied shell. For beta spectra, we calculate how the nuclear charge distribution, recoil and radiative corrections affect the energy dependence.

## What the two measurements can establish

For some nuclei we can measure both the branching ratio and the beta spectrum. This gives us two determinations of $b$ in the same transition, with different experimental uncertainties and different demands on theory. Across nuclei, the different proportions of Fermi and Gamow–Teller strength let us constrain the scalar and tensor couplings in a joint fit.

We quote the tensor coupling relative to the axial-vector coupling, $C_T/C_A$, and the scalar coupling relative to the vector coupling, $C_S/C_V$. Our target uncertainties are a few times $10^{-4}$ on $\mathrm{Re}(C_T/C_A)$ and a few times $10^{-3}$ on $\mathrm{Re}(C_S/C_V)$. For new interactions with couplings of order unity, this precision can probe mass scales of order 10 TeV, complementary to direct searches at the LHC. The same data will provide new benchmarks for electron-capture calculations and test whether the discrepancies in older measurements persist.

## Further reading

- T. D. Lee and C. N. Yang, [*Phys. Rev.* **104**, 254 (1956)](https://doi.org/10.1103/PhysRev.104.254).
- J. D. Jackson, S. B. Treiman and H. W. Wyld, [*Phys. Rev.* **106**, 517 (1957)](https://doi.org/10.1103/PhysRev.106.517).
- W. Bambynek et al., [*Rev. Mod. Phys.* **49**, 77 (1977)](https://doi.org/10.1103/RevModPhys.49.77).
- M. González-Alonso, O. Naviliat-Cuncic and N. Severijns, *Prog. Part. Nucl. Phys.* **104**, 165 (2019).
- A. Falkowski, M. González-Alonso and O. Naviliat-Cuncic, [*JHEP* **04**, 126 (2021)](https://doi.org/10.1007/JHEP04(2021)126).

[Our publications](/publications)
