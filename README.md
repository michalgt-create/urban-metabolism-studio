# URBAN METABOLISM
## Interactive Design Research Studio

An interactive design research archive exploring urban metabolism through generative art, environmental data and human interaction.

[Gallery](./index.html) · [Bilingual catalogue](./documentation/CATALOG.md) · [Version log](./CHANGELOG.md)

EXP 01 and EXP 04 use simulated signals. EXP 05 includes dated observations, documented survey profiles and labelled calibration. V003 supports optional camera input on consent. Each work runs in a standalone HTML document. The gallery uses relative URLs, system fonts and unedited browser stills. No installation, build, keys, microphone, camera or external data service is required.

### Publication workflow

1. Keep working files and data outside this repository. Check rights, privacy, simulation labels and dependencies before adding any approved version.
2. Use a new path for each release, such as `experiments/expNN/vNNN/index.html`. Keep all earlier documents, previews and checksum lines intact. Set a unique screenshot path under `previews/`.
3. Compare all previously recorded hashes using `sha256sum -c documentation/SHA256SUMS` before appending new entries. Compare against the previous commit to rule out overwritten files. These controls detect changes. They do not lock a branch.
4. Update the gallery, version links, catalogue and change log. Preview from a project subpath and test interaction before committing on main with an English summary.
5. The intended Pages source is main at the repository root. Verify each URL after deployment, including earlier versions and screenshot links.

No license has been added. Only publication-ready materials belong here.
