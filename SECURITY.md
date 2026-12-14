# Security policy

## Scope

This repo's security surface is its CI supply chain: the workflow definitions, the pinned upstream revisions they fetch (Scion-Project/scion-kernel, SPIRV-Headers, Mesa), and the integrity of the artifacts they produce. The artifacts are binaries intended to run on devices, so provenance matters.

Current measures:

- Upstream sources are fetched at full pinned commit SHAs, never floating branches.
- Workflows run only via `workflow_dispatch`, which requires write access to this repo.
- No Apple OS images or firmware are built, stored, or uploaded.

## Reporting

Report suspected supply-chain or artifact-integrity issues through GitHub's private vulnerability reporting on this repository (Security → Report a vulnerability). If private reporting is unavailable, open an issue describing the class of problem without exploit details, and a maintainer will follow up.

Please include: the workflow and run link, the pin or step involved, and what you observed. Reports about upstream projects (Mesa, scion-kernel, SPIRV-Headers) belong with those projects; tell us too if a pin here is affected.
