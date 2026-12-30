<div align="center">

<img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441778/zgskue8vqbh15i7pnnev.png" alt="FracSTAT Logo" width="280" />

### FracSTAT Documentation & Download Portal
**Official website, User Manual v1.0.2, per-tab reference pages, video tutorials, and Windows `.exe` installer portal for [FracSTAT](https://github.com/sachi5908/FracSTAT).**

<p>
  <a href="https://sachi5908.github.io/FracSTAT_Documentation/">
    <img src="https://img.shields.io/badge/Live_Site-Online-0284c7?style=flat-square&logo=githubpages&logoColor=white" alt="Live Site" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/releases/latest">
    <img src="https://img.shields.io/github/v/release/sachi5908/FracSTAT?style=flat-square&color=0ea5e9&label=FracSTAT" alt="Latest FracSTAT Release" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/releases">
    <img src="https://img.shields.io/github/downloads/sachi5908/FracSTAT/total?style=flat-square&color=10b981&label=App_Downloads" alt="App Downloads" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/stargazers">
    <img src="https://img.shields.io/github/stars/sachi5908/FracSTAT?style=flat-square&color=f59e0b&label=App_Stars" alt="FracSTAT Stars" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT_Documentation/stargazers">
    <img src="https://img.shields.io/github/stars/sachi5908/FracSTAT_Documentation?style=flat-square&color=6366f1&label=Docs_Stars" alt="Docs Stars" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Docs_License-CC_BY_4.0-4f46e5?style=flat-square" alt="CC BY 4.0 License" />
  </a>
</p>

<p>
  <a href="https://github.com/sachi5908/FracSTAT/releases/download/v1.0.2/FracSTAT-Setup-1.0.2-x64.exe">
    <img src="https://img.shields.io/badge/Download_Now-FracSTAT_v1.0.2_(.exe)-059669?style=for-the-badge&logo=windows&logoColor=white" alt="Download FracSTAT v1.0.2 Windows Installer" />
  </a>
  <a href="https://sachi5908.github.io/FracSTAT_Documentation/introduction.html">
    <img src="https://img.shields.io/badge/Read_the_Docs-User_Manual_v1.0.2-0284c7?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Read the Docs" />
  </a>
</p>

<br />

<img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1788062968/c1b5968ghsqw9yjeuzea.png" alt="FracSTAT Application Interface" width="860" />

</div>

---

> [!TIP]
> **FracSTAT v1.0.2 Windows Installer (`.exe`) Is Now Available!**
> Download the standalone Windows 10/11 (x64) installer directly - no Python installation required:
> - **Direct Installer:** [`FracSTAT-Setup-1.0.2-x64.exe`](https://github.com/sachi5908/FracSTAT/releases/download/v1.0.2/FracSTAT-Setup-1.0.2-x64.exe)
> - **Download Portal (with quick registration):** [sachi5908.github.io/FracSTAT_Documentation](https://sachi5908.github.io/FracSTAT_Documentation/)
> - **Setup Guide:** [installation.html](https://sachi5908.github.io/FracSTAT_Documentation/installation.html)

**Live site:** https://sachi5908.github.io/FracSTAT_Documentation/

This repository contains **only the website**. The FracSTAT application itself (Python / PySide6) lives in a separate repository: https://github.com/sachi5908/FracSTAT

---

## What this site documents

FracSTAT unifies fracture digitization, topological analysis, statistical characterization, stress evaluation, and uncertainty quantification into a single application, so a dataset never has to be transferred between tools. The docs are organized to mirror the application's three analyzers:

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1787857444/ujfc28etlavxa6n0kx1t.png" alt="Static Analyzer" width="100%" /><br />
      <strong>Static Analyzer</strong>
    </td>
    <td align="center" width="33%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1787857458/cr3paw0btumswczshi5k.png" alt="Dynamic Analyzer" width="100%" /><br />
      <strong>Dynamic Analyzer</strong>
    </td>
    <td align="center" width="33%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1787857468/ta1gkqrsozesn24pfvbl.png" alt="Uncertainty Analyzer" width="100%" /><br />
      <strong>Uncertainty Analyzer</strong>
    </td>
  </tr>
</table>

| Section | Pages | Covers |
| --- | --- | --- |
| Getting Started | `introduction.html`, `installation.html`, `launcher.html` | Rationale and references, Windows `.exe` & source install steps, launcher/home-screen workflow |
| Application Pages | `projects.html`, `settings.html`, `trace-map.html` | Recent-project management, global preferences, and the Trace Map digitizing workflow |
| Static Analyzer | `docs_static_*.html` (9 pages) | Map, Histogram, CDF, Rose, Stereonet, Connectivity, Intensity, Profile, Results tabs |
| Dynamic Analyzer | `docs_dynamic_*.html` (6 pages) | Map, Rose, Mohr, Stereonet, Table, Method tabs |
| Uncertainty Analyzer | `docs_uncertainty_*.html` (2 pages) | Monte Carlo and Latin Hypercube Sampling tabs |
| Video Tutorials | `tutorial.html` | Filterable video gallery with a fullscreen lightbox |
| PDF User Manual | `manual.html` | Embedded viewer and download link for the complete User Manual PDF |
| Legal | `privacy-policy.html`, `license.html`, `disclaimer.html`, `terms-of-use.html`, `contact.html` | Software and documentation license terms, third-party dependency licenses, policies, contact details |

Each documentation page corresponds to a tab module in the application source (for example `docs_static_rose.html` documents `static_analyzer/tabs/static_rose_tab.py`).

---

## Technology

Dependency-free by design: hand-written HTML, one stylesheet, and modular vanilla JavaScript. There is no build step, no bundler, no static-site generator, and no `node_modules`. Any static web server - or GitHub Pages - can serve the directory as-is.

- **HTML5** - one file per documentation page
- **`style.css`** - all site styling, including the docs layout, sidebar, download modal, world heatmap, and dark-code blocks
- **`script.js`** - sidebar generation, Previous/Next pagination, AJAX page routing, tutorial gallery, video lightbox
- **`fracstat-stats.js`, `fracstat-worldmap.js`, `fracstat-download-popup.js`** - registration-to-download modal and interactive global usage heatmap
- **Cloudinary** - hosts the logo, favicon, screenshot assets, and the v1.0.2 User Manual PDF embedded in `manual.html`

---

## Repository layout

```text
.
├── index.html                       # Marketing landing page (animated fracture-network hero + download portal)
├── animated_logo_loader.html        # Animated logo, embedded by the index.html preloader
│
├── introduction.html                # User Manual v1.0.2 - rationale, comparison, references
├── installation.html                # Windows (.exe) / macOS / Linux install walkthrough
├── launcher.html                    # FracSTAT home screen and project workflow
├── projects.html                    # Recent projects, import, open and removal workflow
├── settings.html                    # Application-wide preferences and defaults
├── trace-map.html                   # Complete Trace Map digitizing guide and key map
│
├── docs_static_map.html             # ── Static Analyzer (9 tabs)
├── docs_static_histogram.html
├── docs_static_cdf.html
├── docs_static_rose.html
├── docs_static_stereonet.html
├── docs_static_connectivity.html
├── docs_static_intensity.html
├── docs_static_profile.html
├── docs_static_results.html
│
├── docs_dynamic_map.html            # ── Dynamic Analyzer (6 tabs)
├── docs_dynamic_rose.html
├── docs_dynamic_mohr.html
├── docs_dynamic_stereonet.html
├── docs_dynamic_table.html
├── docs_dynamic_method.html
│
├── docs_uncertainty_montecarlo.html # ── Uncertainty Analyzer (2 tabs)
├── docs_uncertainty_lhs.html
│
├── tutorial.html                    # Video tutorial gallery
├── manual.html                      # PDF User Manual v1.0.2 viewer (embedded Cloudinary PDF)
├── contact.html                     # ── Legal / informational
├── disclaimer.html
├── license.html
├── privacy-policy.html
├── terms-of-use.html
│
├── data/
│   └── world-countries.geojson      # Country boundary outlines for the global download map
├── fracstat-stats.js                # Download config, registration store & aggregation
├── fracstat-worldmap.js             # Interactive world heatmap & country ranking list
├── fracstat-download-popup.js       # Registration popup that redirects to the v1.0.2 installer
├── script.js                        # Site-wide behaviour + navigation source of truth
├── style.css                        # Site-wide styles
├── LICENSE                          # CC BY 4.0 legal text (verbatim)
├── NOTICE                           # Copyright, attribution string, license scope
└── README.md
```

---

## Running locally

Because pages are fetched over `fetch()` for AJAX navigation, opening the files directly via `file://` will break in-site navigation. Serve the folder over HTTP instead:

```bash
git clone https://github.com/sachi5908/FracSTAT_Documentation.git
cd FracSTAT_Documentation
python -m http.server 8000
```

Then open http://localhost:8000/ (landing page) or http://localhost:8000/introduction.html (docs entry point).

---

## How the navigation works

Two ordered lists near the top of `script.js` are the single source of truth for site navigation. **Do not hard-code sidebar links or Previous/Next buttons inside individual HTML pages** - they are generated at runtime.

- **`SIDEBAR_SECTIONS`** - the grouped, collapsible sidebar. Every page ships an empty `<aside class="docs-sidebar" id="docsSidebar"></aside>`; `renderSidebar()` fills it and marks the current page active.
- **`PAGE_ORDER`** - the flat, linear reading order used by the Previous/Next buttons. `renderPaginationNav()` appends or updates a `.pagination-nav` block at the bottom of `.docs-content-inner`. A page absent from `PAGE_ORDER` is skipped rather than guessed at.
- **`SIDEBAR_FOOTER_LINKS`** - the small plain-text legal links below the sidebar accordion.

A section entry may also be a standalone button rather than a collapsible group by setting `isButton: true` with an `href` (used by `tutorial.html` and `manual.html`); its glyph comes from `SIDEBAR_BUTTON_ICONS` via an optional `icon` key, defaulting to `video`.

`loadPage()` implements the AJAX router: it fetches the target page, swaps only `.docs-content-inner`, updates history via `pushState`, then re-runs `initDynamicBehaviors()`. This is why page-specific JavaScript must live in `script.js` and be invoked from `initDynamicBehaviors()` - an inline `<script>` inside a page body runs only on a hard load and silently stops working after an AJAX navigation. The same applies to CSS: a page-level `<style>` block sits outside `.docs-content-inner` and is discarded on in-site navigation, so **all styling must live in `style.css`**. Only same-site `.html` links are intercepted; external links (such as the Google Drive PDF) pass straight through.

---

## Related repositories

| Repository | Contents |
| --- | --- |
| [FracSTAT](https://github.com/sachi5908/FracSTAT) | The application - `main.py`, `launcher.py`, `core/`, `static_analyzer/`, `dynamic_analyzer/`, `uncertainty_analyzer/`, `ui_common/`, `pages/`, and Windows `.exe` releases |
| [FracSTAT_Documentation](https://github.com/sachi5908/FracSTAT_Documentation) | This documentation website |
| [FracSTAT_Presentation](https://sachi5908.github.io/FracSTAT_Presentation/) | Project presentation slides |

The application requires Python 3.10 or newer (when running from source) and is built on PySide6, matplotlib, NumPy, pandas, SciPy, PyKrige, powerlaw, OpenCV, Pillow, CairoSVG, svgpathtools, ReportLab, python-docx, and openpyxl. See `requirements.txt` in the application repository for the pinned floors and the versions each release was verified against.

---

## Authors & Collaborating Institutions

<div align="center">
<table>
  <tr>
    <td align="center" width="20%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441757/fxhdqjaubg97isbsuwk3.png" alt="DHSGSU" height="52" /><br />
      <sub>DHSGSU</sub>
    </td>
    <td align="center" width="20%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441830/oybkjuodbw0j3qxlncvk.png" alt="WIHG" height="52" /><br />
      <sub>WIHG</sub>
    </td>
    <td align="center" width="20%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1798647738/logo-iitk_ekx0gz.png" alt="IIT Kanpur" height="52" /><br />
      <sub>IIT Kanpur</sub>
    </td>
    <td align="center" width="20%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1798647738/logo-du_zlzemp.png" alt="Dibrugarh University" height="52" /><br />
      <sub>Dibrugarh University</sub>
    </td>
    <td align="center" width="20%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441788/z2ylzwbxiaqttyrphk7p.png" alt="CSIR-NGRI" height="52" /><br />
      <sub>CSIR-NGRI</sub>
    </td>
  </tr>
</table>
</div>

- **Sachida Nanda Mahanta** - Department of Applied Geology, Dr. Harisingh Gour Vishwavidyalaya, Sagar, Madhya Pradesh, India
- **Priyadarshi Chinmoy Kumar\*** - Wadia Institute of Himalayan Geology, 33 GMS Road, Dehradun, India
- **Jitender Kumar** - Wadia Institute of Himalayan Geology, 33 GMS Road, Dehradun, India
- **Animesh Mandal** - Department of Earth Sciences, Indian Institute of Technology, Kanpur, India
- **Tapos Kumar Goswami** - Department of Applied Geology, Dibrugarh University, Assam, India
- **Kalachand Sain** - CSIR-National Geophysical Research Institute, Hyderabad, India

Contact addresses are listed on [contact.html](contact.html).

---

## Citation

If FracSTAT or this documentation supports your research, please cite the corresponding FracSTAT publication or software release:

> Mahanta, S. N., Kumar, P. C., Kumar, J., Mandal, A., Goswami, T. K., & Sain, K. (2027). *FracSTAT: an integrated open-source platform for fracture statistics, stress-based and uncertainty analysis* (Version 1.0.2) [Computer software]. https://github.com/sachi5908/FracSTAT

---

## License

The documentation content in this repository - the prose on every page, the tables, diagrams and annotated screenshots, and the PDF User Manual - is licensed under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) license (CC BY 4.0). You may share and adapt it, including commercially, provided you give credit, link to the license, and indicate any changes.

Suggested attribution:

> FracSTAT Documentation, FracSTAT Project - licensed under CC BY 4.0
> https://creativecommons.org/licenses/by/4.0/

The site machinery in this repository (`script.js`, `style.css`) is offered under the **MIT License** instead, so it can be reused without the attribution requirement that applies to the prose. The FracSTAT application itself is MIT-licensed in its [own repository](https://github.com/sachi5908/FracSTAT).

Not covered by CC BY 4.0: the FracSTAT name and logo, and any third-party figures, equations, or excerpts reproduced here under attribution to their original publications - cite the original source for those.

- [LICENSE](LICENSE) - the verbatim CC BY 4.0 legal text
- [NOTICE](NOTICE) - copyright, attribution string, and the full scope carve-outs
- [license.html](license.html) - the same terms on the site, plus third-party dependency licenses

© 2027 FracSTAT Project.
