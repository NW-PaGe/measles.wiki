This Nextstrain build follows the structure detailed in the [Pathogen Repo Guide](https://github.com/nextstrain/pathogen-repo-guide). This wiki contains specific information that will be useful for adaptations beyond changing the focal state/division. Most adaptation should still be possible by modifying just a few files. This description will focus on those files.

Mainly, this build contains two primary workflows for the analysis of measles virus data:
- ingest/ [link to ingest workflow] Download data from [source], clean, format, and curate it..
- phylogenetic/ [link to phylogenetic workflow] Subsample data and make phylogenetic trees for use in nextstrain.

This build follows the following directory structure:
```
.
├── CHANGELOG.md
├── README.md
├── ingest
├── nextclade
├── nextstrain-pathogen.yaml
├── phylogenetic
└── shared
```
- `ingest/`: Workflow for pulling data from NCBI and reformatting metadata. See [ingest}(https://github.com/DOH-DAH0303/measles/wiki/Ingest).
- `nextclade/`: Workflow for producing the nextclade dataset.
- `nextstrain-pathogen.yaml`: Enables `nextstrain run` capability, and `nextstrain build` from any directory location.
- `phylogenetic/`: Workflow for performing phylogenetic Analysis. See [phylogenetic](https://github.com/DOH-DAH0303/measles/wiki/Phylogenetic).
- `shared`: Python scripts and functions shared across workflows.