# NozeDock Software License & Open-Source Notices

## Part 1. NozeDock Academic and Non-Commercial Software License

Copyright (c) 2026 JaeGyeong Noh (Comatpu). All rights reserved.

### 1. Grant of License (Academic, Educational, and Non-Commercial Use)
Subject to the terms of this License, the copyright holder grants you a free, worldwide, non-exclusive, non-transferable, revocable license to download, install, and use the NozeDock software binary solely for personal, educational, academic, and non-profit scientific research purposes (including use in university or public research laboratories and generation of figures, videos, or docking results for academic publications and presentations).

### 2. Restrictions
Except with prior written permission from the copyright holder, you may NOT:
- **(a)** use the Software for commercial, for-profit, or fee-for-service purposes;
- **(b)** redistribute, sell, rent, lease, sublicense, or re-host copies of the Software or any modified version thereof; or
- **(c)** reverse engineer, decompile, disassemble, modify, adapt, or create derivative works of the proprietary NozeDock components, except to the extent such restriction is prohibited by applicable law or required by the licenses of bundled LGPL components to allow modification of those LGPL components and debugging of such modifications.

### 3. Independent Third-Party Open-Source Components
NozeDock bundles and interoperates with independent third-party open-source software packages listed in **Part 2** below. Nothing in this License restricts your rights under, or supersedes the terms of, the applicable open-source licenses governing those separate third-party components.

### 4. Disclaimer of Warranty and Limitation of Liability
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY OF SCIENTIFIC RESULTS, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR OR COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## Part 2. Third-Party Open-Source Notices

NozeDock incorporates and interoperates with open-source software developed by the scientific and open-source communities. Each third-party component remains the property of its respective copyright holders and is governed by its own license terms.

Full license texts and notices are bundled inside the NozeDock runtime package (`LICENSE`, `LICENSES.chromium.html`, `resources/app/public/licenses/`, `resources/app/runtime/windows/licenses/`, `resources/app/runtime/windows/python/`, `resources/app/runtime/windows/third-party/`, and individual Python `*.dist-info` directories).

### Molecular Docking, Chemistry & Structure Preparation
- **AutoDock Vina** (including **Boost** C++ libraries) — Apache License 2.0 & Boost Software License 1.0  
  Copyright (c) The Scripps Research Institute / Forli Lab (`AutoDock-Vina-LICENSE.txt`, `Boost-LICENSE.txt`).
- **AutoGrid 4.2.8 & AutoDock4Zn parameters** — GNU General Public License v2.0 or later (`GPL-2.0-or-later`)  
  Invoked strictly as an independent external command-line executable over file I/O. The full `COPYING` license text, corresponding upstream source archive (`source-6d2847b.zip`), and reproducible Windows build script (`build-autogrid.py`) are bundled directly inside the runtime under `resources/app/runtime/windows/third-party/AutoGrid/` and `resources/app/server/ad4zn/`.
- **RDKit** (Python & WebAssembly `@rdkit/rdkit`) — BSD 3-Clause License  
  Copyright (c) Greg Landrum and RDKit contributors (`RDKit.txt`).
- **Meeko** — GNU Lesser General Public License v2.1 or later (`LGPL-2.1-or-later`)  
  Copyright (c) Forli Lab / Scripps Research. Distributed as an unmodified Python package under `runtime/windows/python/Lib/site-packages/meeko`.
- **ProLIF** — Apache License 2.0  
  Copyright (c) Cédric Bouysset and contributors.
- **MDAnalysis** — GNU Lesser General Public License v3.0 or later (`LGPL-3.0-or-later`)  
  Copyright (c) MDAnalysis Development Team. Distributed as an unmodified Python package under `runtime/windows/python/Lib/site-packages/MDAnalysis`.
- **PDBFixer & OpenMM** — MIT License & Python Software Foundation / BSD-like License  
  Copyright (c) Stanford University and the Authors.
- **Gemmi** — Mozilla Public License 2.0 (`MPL-2.0`)  
  Copyright (c) Global Phasing Ltd.

### 3D Visualization, Video Encoding & Application Runtime
- **3Dmol.js** — BSD 3-Clause License  
  Copyright (c) Nicholas Rego, David Koes, and contributors (University of Pittsburgh).
- **Mediabunny** — Mozilla Public License 2.0 (`MPL-2.0`)  
  Original license and notice files included (`mediabunny.txt`, `mediabunny-NOTICE.txt`).
- **Electron & Chromium** — MIT License & BSD 3-Clause License  
  Copyright (c) Electron contributors & The Chromium Authors (`LICENSE`, `LICENSES.chromium.html`).
- **Python 3.12 & Scientific Python Stack** (`NumPy`, `SciPy`, `Pandas`, `Matplotlib`, `Pillow`, `NetworkX`, `psutil`, `mrcfile`, `mmtf-python`) — PSF License 2.0, BSD 3-Clause, MIT, and Apache 2.0 Licenses.
- **Geist Font** — SIL Open Font License 1.1 / MIT License  
  Copyright (c) Vercel Inc. / The Geist Project Authors.
- **Frontend UI & Protocol Packages** (`React`, `Radix UI`, `Lucide Icons`, `Tailwind CSS`, `@modelcontextprotocol/sdk`, `Zod`, `ws`, `smol-toml`) — MIT and ISC Licenses.
