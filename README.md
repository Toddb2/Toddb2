#  Todd Blacklaw | MPhys Physics — Heriot-Watt University

## About Me

Final-year Integrated Master's Physics student at Heriot-Watt University (graduating 2027), specialising in **Quantum Technologies** and **Free-Space Optical Communications**. I enjoy projects that sit at the intersection of fundamental physics, computational modelling, and real hardware — where equations meet oscilloscopes.

Currently working on my 5th year MPhys project with Dr Ross Donaldson: a modulator-free, optically injection-locked 852 nm transmitter for quantum key distribution ([5th-year-project--OIL](https://github.com/Toddb2/5th-year-project--OIL)). My 4th year project built and characterised a low-cost FSO terminal for QKD, using a modified open-source KORUZA communicator, libRadtran atmospheric modelling, and Qiskit quantum circuit simulation.

---

## 🛠️ Skills & Technologies

| Category | Details |
| :--- | :--- |
| **Quantum Technologies** | QKD (BB84, decoy-state, finite-key), Free-Space Optics, Scintillation modelling, Eavesdropper detection, SPDC source design, Quantum metrology (Fisher information), Quantum error correction (Stim, PyMatching), IBM Quantum hardware |
| **Computational Modelling** | libRadtran (Monte Carlo radiative transfer), Qiskit, Log-normal fading, Statistical analysis |
| **Programming** | Python (NumPy, SciPy, Matplotlib, Qiskit), Java, Bash/Linux |
| **Hardware & Systems** | Raspberry Pi, IRNAS KORUZA FSO terminal, Stepper motor PAT systems, SFP optical transceivers |
| **Dev Tools** | Git, Linux CLI, LaTeX, Docker |

---

## 🌟 Featured Project

### [KORUZA FSO Terminal for QKD](https://github.com/Toddb2/4th-year-project---KORUZA-FSO-QKD)

**4th Year MPhys Research Project — Heriot-Watt University (2025–2026)**

Constructed and characterised a low-cost free-space optical terminal based on the open-source IRNAS KORUZA platform, with the original custom PCB replaced by a Raspberry Pi and off-the-shelf components. The project combines hardware build, atmospheric physics modelling, and quantum channel simulation.

**Key results at 500 m deployment distance:**
- QBER of 1.34–1.38% across all Scottish weather scenarios — well below the 11% Shor–Preskill security threshold
- Secure key rates of 5.3–5.9 kbps
- Intercept-resend eavesdropper raises QBER to ~40%, unambiguously detectable
- Strong turbulence (SI = 1.5) causes insecure conditions for less than 0.4% of link time

**What's in the repo:**
- 📄 Full dissertation (PDF + LaTeX source)
- 🌍 libRadtran Monte Carlo atmospheric modelling for 3 Scottish weather scenarios
- ⚛️ Three Qiskit simulations: BB84 feasibility, eavesdropper detection, scintillation fading
- 🔧 Raspberry Pi hardware code and wiring config (submodule)

---

## 🔬 Independent Projects (2026)

Four self-directed computational projects, each reproducing published results before extending them. Every repo has a README with method, figures, a validation table against the literature, and code that runs from a clean install.

| Project | What it shows |
| :--- | :--- |
| [photon-pair-spectral-purity](https://github.com/Toddb2/photon-pair-spectral-purity) | SPDC joint spectra and heralded-photon purity: 0.80 → 0.993 with Gaussian domain engineering in PPKTP; why bulk LiTaO₃ fails at 1550 nm |
| [satellite-qkd-link-model](https://github.com/Toddb2/satellite-qkd-link-model) | LEO satellite and drone QKD link budget at 785/852/1550 nm with libRadtran atmospheres and decoy-state BB84 (asymptotic + finite-key) |
| [quantum-phase-estimation-loss](https://github.com/Toddb2/quantum-phase-estimation-loss) | When NOON states beat coherent light under photon loss; GHZ parity fringes measured on IBM hardware (ibm_kingston) |
| [qec-threshold-study](https://github.com/Toddb2/qec-threshold-study) | Repetition and surface-code thresholds with Stim/PyMatching, plus a 3-qubit repetition code run on IBM hardware |

---

## 📁 Repositories

| Repo | Description |
| :--- | :--- |
| [5th-year-project--OIL](https://github.com/Toddb2/5th-year-project--OIL) | 5th year MPhys project (in progress) — optically injection-locked 852 nm QKD transmitter |
| [4th-year-project---KORUZA-FSO-QKD](https://github.com/Toddb2/4th-year-project---KORUZA-FSO-QKD) | Full 4th year project — dissertation, QKD simulations, atmospheric modelling |
| [koruza-pi](https://github.com/Toddb2/koruza-pi) | Raspberry Pi control code for the KORUZA FSO terminal |
| [Libradtran-HW](https://github.com/Toddb2/Libradtran-HW) | libRadtran atmospheric radiative transfer scripts |
| [photon-pair-spectral-purity](https://github.com/Toddb2/photon-pair-spectral-purity) | Spectral purity of SPDC photon pairs from engineered nonlinear crystals |
| [satellite-qkd-link-model](https://github.com/Toddb2/satellite-qkd-link-model) | Satellite and drone QKD link model: 785 vs 852 vs 1550 nm |
| [quantum-phase-estimation-loss](https://github.com/Toddb2/quantum-phase-estimation-loss) | Quantum-enhanced phase estimation with photon loss, plus IBM hardware GHZ fringes |
| [qec-threshold-study](https://github.com/Toddb2/qec-threshold-study) | Error-correction thresholds and an IBM hardware repetition code |
| [github-portfolio](https://github.com/Toddb2/github-portfolio) | Portfolio overview |

---

## 📈 Looking Ahead

Looking for PhD research in quantum technologies from 2027, at the intersection of quantum communications, quantum light sources, and photonics. Particularly interested in engineered photon-pair sources and satellite and non-terrestrial QKD.

---

*Heriot-Watt University · Edinburgh · MPhys Physics (Year 5 of 5)*
