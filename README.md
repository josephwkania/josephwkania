### Hi, I'm Joseph Kania 📡

I'm a radio astronomer and research platforms engineer at the University of Manchester.
I work on radio telescope backends, radio frequency interference (RFI), fast radio bursts (FRBs) and pulsars,
21 cm cosmology, and the HPC and data systems underneath them.

- Managed **GREENBURST**, the real-time commensal FRB/pulsar search on the Green Bank Telescope (24,000 h of data),
  in 2021–2023, and I still advise its students and develop it; renovated **ALFABURST** at Arecibo; former member of the **CHIME** collaboration (2020–2024)
- Member of the **Simons Observatory** collaboration since 2024; Research Software Engineer for **Simons Observatory:UK** (2024–2026), now Senior Research Platforms Engineer at the University of Manchester
- Interests: telescope commissioning and calibration, real-time RFI mitigation, measuring pipeline completeness
  with pulse injection, GPU data processing, and reproducible software environments

#### Projects

| Project | What it does |
|---|---|
| [jess](https://github.com/josephwkania/jess) | RFI mitigation for FRB and pulsar search-mode data, with optional GPU acceleration through CuPy ([docs](https://josephwkania.github.io/jess/), [paper](https://doi.org/10.3847/1538-3881/ae0d86)) |
| [radio_transients](https://github.com/josephwkania/radio_transients) | Signed, weekly-rebuilt Apptainer/Docker images of ~15 radio-transient tools for x86/ARM and CPU/CUDA, plus the `rt-run` launcher on PyPI |
| [will](https://github.com/josephwkania/will) | Simulates, injects and detects pulses to measure completeness and how filtering affects pulses ([docs](https://josephwkania.github.io/will/)) |
| [storage_roofline](https://github.com/josephwkania/storage_roofline) | Roofline-style benchmarks for HPC filesystems: latency, bandwidth and metadata rates, run through Slurm |
| [launch_jupyter](https://github.com/josephwkania/launch_jupyter) | One command to start a JupyterLab or VS Code session on a Slurm compute node |
| [pyspid](https://github.com/josephwkania/pyspid) | Control and celestial tracking for the SPID rotator on the WVU 3 m radio telescope |

#### Contributions

- [your](https://github.com/thepetabyteproject/your) / [you-re](https://github.com/devanshkv/you-re): co-developer of the unified radio data reader, including GPU and CPU kernels and Rust performance work
- [GREENBURST](https://github.com/devanshkv/greenburst): pipeline operation, GBT pointing metadata fixes, candidate database, and CI
- [peasoup](https://github.com/josephwkania/peasoup): GPU pulsar search, used as a comparison for my own GPU searches
- [FETCH](https://github.com/devanshkv/fetch), [PRESTO](https://github.com/scottransom/presto), [tpp](https://github.com/thepetabyteproject/tpp), [simonsobs/soconda](https://github.com/simonsobs/soconda), [radiocosmology/draco](https://github.com/radiocosmology/draco)

#### Selected papers

- Kania et al. 2026, *Twenty-four thousand hours of GREENBURST observations with the GBT*, MNRAS — [doi:10.1093/mnras/stag665](https://doi.org/10.1093/mnras/stag665)
- Kania et al. 2026, *Millisecond-cadence Radio Frequency Interference Filters*, AJ — [doi:10.3847/1538-3881/ae0d86](https://doi.org/10.3847/1538-3881/ae0d86)
- Paine et al. 2026, *A targeted search for fast radio bursts from magnetars in elliptical galaxies*, MNRAS — [doi:10.1093/mnras/stag1794](https://doi.org/10.1093/mnras/stag1794)
- Aggarwal et al. 2020, *Your: Your Unified Reader*, JOSS — [doi:10.21105/joss.02750](https://doi.org/10.21105/joss.02750)

Full list: [ORCID 0000-0002-3354-3859](https://orcid.org/0000-0002-3354-3859)

