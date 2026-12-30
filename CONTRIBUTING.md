# Research organization and release workflow

1. Keep one repository per major research direction and one stable numbered directory per study or workstream. Continue new work under new numbered directories.
2. For an approved public study, organize its public materials under `manuscript/`, `data/`, `analysis/` and `results/` as appropriate; include a README and provenance for each published dataset or method.
3. Keep internal workspaces, original Git histories, unapproved drafts, raw confidential records and credentials separate from this public repository. Never merge or push private Git histories into it. Export only specifically approved public files and verify the staged diff.
4. Use the DOI, version and (when available) release tag or immutable commit for every cross-programme dependency. Do not copy a module into multiple research directions as independent sources of truth. If reusable code must be consumed programmatically, pin an approved public dependency to a release or commit.
5. Keep the default branch current with approved materials; create a versioned Git tag and Release for each frozen public research package, referencing its publication DOI and relevant data versions. Never rewrite published tags.
6. Preserve prior working repositories and their histories. Historical provenance can be documented privately; public release histories start from reviewed exports only.
7. Check rights, licenses and redistribution permissions before adding any manuscript, data, code or results. Links to publication records are preferred until the exact public material has been verified.
