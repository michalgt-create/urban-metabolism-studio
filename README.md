# URBAN METABOLISM

**Created by Michal Seri & Yehuda Mizrahi**  
**מיכל סרי ויהודה מזרחי**

A Data-Driven Interactive Installation

Design&AI  
M.Des. | Design for Technological Environments  
HIT | Holon Institute of Technology  
2026

## Live installation | EXP 05 V006.5

**[Open Rising Voices](https://michalgt-create.github.io/urban-metabolism-studio/experiments/exp05/v006-5/)** · [Gallery](https://michalgt-create.github.io/urban-metabolism-studio/) · [Operator manual](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/guide.html) · [Creative Evolution Tree](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/evolution.html)

In a slowly turning image of Tel Aviv, two monitoring sites share a mean particulate concentration. Stay with the image and their histories separate. Beside it, ordinary remarks fade faster than the marks they accompany.

![The approved artwork in a browser with simulated speakers and no camera](previews/exp05-v006-5.jpg)

## Project overview

Urban Metabolism treats the city as a living system. A coastal edge, a dense core, moving air and directional traffic occupy a shared volume. Local measurements change the way light travels through the drawn material. The camera is optional.

## Design concept

We move through a city. What stays behind? The work places three durations side by side. A message passes in seconds, a visitor can choose to stay, and a survey accumulates observations over months.

## Research context

The study asks how a visual comparison can preserve differences that a mean conceals. In the campaign, Yefet and Yehuda HaMaccabi both averaged 17.4 µg/m³. They recorded zero and three days respectively over the daily reference of 37.5 µg/m³. Coverage may differ. The count is not a chronology or a health assessment.

## Environmental data sources

Weather observations come from the Israel Meteorological Service. IMS is not responsible for the data or their use and is not a party to this publication. The Ministry of Environmental Protection supplied air monitoring summaries. Israel's Central Bureau of Statistics published the Route 20 profiles. Municipal material provides geographic references and a local noise survey. [See dates, tables, limits and original sources](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/sources.html).

## Data-to-material translation

| Input | Visual action | Limit |
| --- | --- | --- |
| Local PM2.5 mean | Changes opacity in a station fold | No neighborhood interpolation |
| Reported days above reference | Leaves one seam per day | Dates cannot be reconstructed |
| Wind speed and bearing | Stretches and directs fibers | Station readings only |
| Relative humidity and temperature | Modulate highlights and flexibility | Artistic mappings |
| Hourly traffic profile | Modulates pulse and density | Survey average, not speed |
| Short Leq sample | Produces a localized vibration | No audio or live feed |

## Material grammar

Porous edges, capillaries and folds retain their own forms across changing states. Only selected marks encode a measurement. The sea is bounded by a fixed mask. Lost Time is an isolated subtraction study with no quantitative claim.

## Interaction design

Choose 1 for an overview, 2 for focus and 3 for discovery. Stay while a ring closes to reveal an available history. The filament, optional geography and the studio legend let a viewer move between immersion and inspection.

## Rising Voices

Participation introduces a colored drawing and a fictional handle. A local worker estimates face landmarks. A quality gate selects a stable, well-framed crop and converts it to a drawing. A ring closes around the new portrait before its first message. The studio shows framing feedback. The system selects fictional Hebrew lines from a finite bank. These are not participant quotations. It does not infer beliefs, emotions or identity. A focused PM reading can influence timing and weighting. A simulation supports up to four fictional figures.

## Technology stack

HTML, CSS, JavaScript, WebGL2, GLSL, Canvas, MediaDevices, Web Workers, MediaPipe Tasks Vision, WebAssembly and embedded JSON. Python packages the private build. Git tracks versions. GitHub Pages serves static files. [Architecture and processing details](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/technology.html).

## Privacy and ethical considerations

Obtain consent outside the interface before enabling video. Keep bystanders out of the frame. Video is processed locally, without audio. The entrance zone gates participation after detection. A camera preference may persist in local storage. Session storage holds dialogue history and alias sequence state. Use the participant list for removal, then stop the camera and reset the appropriate session. The web host receives ordinary page requests.

## System architecture

The archive feeds a material mapper and a procedural renderer. The studio controls selection and visibility. A separate local camera path handles either distance or portrait capture. Dialogue memory controls repetition independently of environmental memory. [System diagram](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/technology.html).

## Creative evolution

EXP 01 tested a simulated membrane. EXP 04 introduced a spatial city. EXP 05 moved from dated records into parallel material studies, a unified body, the filament, a dynamic legend and social participation. Private branches are described without distributing them. [Bilingual catalogue](documentation/CATALOG.md) · [Change log](CHANGELOG.md).

## Repository structure

- [Gallery source](index.html) and [browser stills](previews/).
- [Final standalone source](experiments/exp05/v006-5/index.html) with embedded runtime, observations, texts and shaders.
- [Documentation](documentation/v006-5/) and [checksums](documentation/SHA256SUMS).

## How to run

Use the installation link above, or extract the standalone HTML and open it in a modern desktop browser. No build, credentials or camera are required for viewing. Allow the first load to finish. The file is approximately 24.8 MiB.

## Camera and hardware requirements

Use Chrome or Edge with JavaScript, WebGL2 and a wide display. The camera path requires browser permission, a secure context and a compatible video input. Portrait capture also uses SIMD WASM. An internal or external camera can be selected. Test on the target computer before a presentation.

## Operating instructions

For a camera-free rehearsal choose Studio, section 05, advanced settings and one to four figures. Leave the camera off. H enters exhibition mode. Esc exits. Use the explicit video stop control after participation. [Hebrew and English instructions](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/guide.html).

## Limitations

The default atlas combines different periods. It cannot estimate exposure, explain a pollution source, predict air quality or monitor current conditions. Positions are approximate. Lighting, occlusion and crossing paths may affect tracking. The on-screen header reads 05.006.5. The submitted file is identified by path, metadata and checksum.

## AI disclosure

Michal Seri and Yehuda Mizrahi made the design decisions. ChatGPT supported research organization, programming, testing and documentation. MediaPipe estimates face geometry locally. Rule-based dialogue, image filters and environmental mappings do not infer participant intent.

## References

[Source register](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/sources.html) · [Third-party notices](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/notices.html) · [Technical documentation](https://michalgt-create.github.io/urban-metabolism-studio/documentation/v006-5/technology.html)

No new license is granted for the original work. The third-party notices cover their respective components.

## Version information

05.006.5 | 14 December 2026 | Design approved | Parent 05.006.4

SHA-256 `d36703df85daccddb954ceafe27a35a03bd2839b99312f7cbf8816fa1a2153b3`

### Publication workflow

Preserve original documents, previews and version links. Keep private working material out of the public tree. Use new numbered paths for each approved version. Validate the previous manifest and compare tracked files before appending new checksums. Review rights, privacy, labels, relative links and dependencies. Test from the project subpath. Publish only reviewed content on main at the root, then verify the deployment and legacy links. Checksums detect changes without locking a branch.
