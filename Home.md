<!-- generated from wiki/src/Home.md by tools/refs_bib.py - edit the source -->

# OpenGonio wiki

Open-source four-axis gonioreflectometer and 3D scanner. It measures the bidirectional reflectance distribution function (BRDF) of flat samples and scans objects in 3D. Design follows Ansari-Asl et al. (2024), rebuilt for under \$630 in parts, with no soldering, drilling, sawing or crimping.

New here? The **project map** on the website (`docs/explore/`) shows the whole project as a clickable map with a guided tour in plain words. Inside (`docs/inside.html`) opens up the software, tests, firmware, wiring and roadmap, and the control app (`docs/app/`) runs in the browser on the simulated machine.

| Page                                                                                                                                                                                                                                 | Contents                                                               |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| [How it works](How-it-works) · [Glossary](Glossary)                                                                                                                                                                            | BRDF, geometry, the four axes, one measurement; every term in one line |
| [Machine](Machine) · [Hardware](Hardware)                                                                                                                                                                                      | axes, subsystems, cost                                                 |
| [Tools and joins](Tools-and-joins) · [CAD](CAD)                                                                                                                                                                                | joins without tools; 3D files, Onshape                                 |
| [Calibration](Calibration)                                                                                                                                                                                                        | angles, camera response, absolute reflectance, drift                   |
| [3D scanning](3D-scanning)                                                                                                                                                                                                        | fixed camera, visual hull, photogrammetry, photometric stereo          |
| [Software](Software) · [Commands](Commands)                                                                                                                                                                                    | `opengonio`, simulator, every command                                  |
| [Build guide](Build-guide) · [Theory](Theory)                                                                                                                                                                                  | how steps work; all equations                                          |
| [Test materials](Test-materials) · [Extend](Extend) · [Repository map](Repository-map)                                                                                                                                      | samples; changing the design; where files are                          |
| [Paper](Paper)                                                                                                                                                                                                                    | manuscript for *HardwareX*, build, status                              |
| [Bibliography](Bibliography)                                                                                                                                                                                                      | every scholarly source, APA 7                                          |
| Appendices [A](Appendix-A-Measurement) · [B](Appendix-B-Reflectance-models) · [C](Appendix-C-Calibration-and-3D) · [D](Appendix-D-Standards-and-colour) · [E](Appendix-E-Hardware) · [F](Appendix-F-Mixed-reality) | background papers by topic, with what each is used for                 |

Start: [README](https://github.com/Normansrule/Gonioreflectometer-Open-Source/blob/main/README.md). Parts: [BOM.md](https://github.com/Normansrule/Gonioreflectometer-Open-Source/blob/main/BOM.md). Wiring: [WIRING.md](https://github.com/Normansrule/Gonioreflectometer-Open-Source/blob/main/WIRING.md). Step checklists: [phases](https://github.com/Normansrule/Gonioreflectometer-Open-Source/blob/main/phases).

## References

Ansari-Asl, M., Barbieri, M., Obein, G., & Hardeberg, J. Y. (2024). Optical and electromechanical design and implementation of an advanced multispectral device to capture material appearance. *Journal of Imaging*, *10*(3), 55. <https://doi.org/10.3390/jimaging10030055>
