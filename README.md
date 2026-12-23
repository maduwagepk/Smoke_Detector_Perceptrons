# Photoelectric Smoke Detector

**Team Perceptrons — EN2091 Laboratory Practice and Projects**  
Department of Electronic and Telecommunication Engineering, University of Moratuwa

<p align="center">
  <img src="media/photos/prototype-exterior.webp" width="46%" alt="Assembled smoke detector">
  <img src="media/photos/prototype-open.webp" width="46%" alt="Prototype with enclosure opened">
</p>

An academic prototype combining photoelectric smoke sensing, analog signal processing, discrete digital logic and AC/battery power management. PCB revision 1.0 was fabricated; revision 2.0 and earlier designs are retained for reference.

## Operating principle

Pulsed infrared illumination → optical chamber and photodiode → amplification and peak detection → comparator → counter and alarm. The counter provides frequency-selection feedback to the pulse controller.

| Design parameter | Mid-evaluation value |
| --- | --- |
| Nominal supply | 5 V |
| Normal / elevated sampling period | ≈ 7 s / 1 s |
| Power pulse / LED pulse | ≈ 7 ms / 0.7 ms |
| High-pass cutoff | ≈ 338.6 Hz (calculated) |
| Analog bias reference | 100 mV |

Reported design values from the team's September 2026 mid-evaluation presentation, not verified final measurements.

## PCB design

<p align="center">
  <img src="media/pcb/pcb-3d.webp" width="55%" alt="Altium PCB rendering">
  <img src="media/photos/pcb-populated-top.webp" width="38%" alt="Populated prototype board">
</p>

[PCB layout screenshot](media/pcb/pcb-layout.webp) · [PCB 1.0 Altium project](hardware/pcb/rev-1.0/2_Smoke_detector.PrjPcb) · [Manufacturing package](hardware/manufacturing/)

## Mechanical design

<p align="center">
  <img src="media/cad/enclosure-exploded.webp" width="85%" alt="Exploded enclosure CAD assembly">
</p>
<p align="center">
  <img src="media/cad/chamber-exploded-top.webp" width="46%" alt="Optical chamber exploded view">
  <img src="media/cad/chamber-exploded-underside.webp" width="46%" alt="Optical chamber underside exploded view">
</p>

[Alternate exploded assembly](media/cad/enclosure-exploded-perspective.webp) · [SolidWorks and exported files](mechanical/chamber-and-enclosure/)

## Project files

| Directory | Contents |
| --- | --- |
| [hardware/](hardware/) | Fabricated PCB 1.0 and manufacturing files |
| [mechanical/](mechanical/) | Chamber and enclosure CAD, STL and STEP files |
| [development/](development/) | Historical Altium designs and LTspice simulations |
| [media/](media/) | Original prototype photographs and design screenshots |

Open the native projects using Altium Designer, SolidWorks or LTspice as appropriate. Simulation models and reference documents held in the separate private review materials require permission review and local setup; some historical simulations have unresolved dependencies or convergence errors. The Gerber package and CAD screenshots have not been independently matched to the fabricated revision.

**Project status:** Educational prototype; functional performance and safety compliance have not been independently validated. Not for life-safety use. No open-source license has been assigned. Confirm team and third-party permissions before public release.
