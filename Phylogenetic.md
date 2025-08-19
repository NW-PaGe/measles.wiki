Phylogenetic workflow details here.
```
.
├── README.md
├── Snakefile
├── auspice
│   ├── measles_N450.json
│   ├── measles_N450_tip-frequencies.json
│   ├── measles_genome.json
│   └── measles_genome_tip-frequencies.json
├── build-configs
│   ├── ci
│   ├── nextstrain-automation
│   └── state_focused
├── data
│   ├── metadata.tsv
│   ├── metadata.tsv.zst
│   ├── sequences.fasta
│   └── sequences.fasta.zst
├── defaults
│   ├── auspice_config_N450.json
│   ├── auspice_config_genome.json
│   ├── colors.tsv
│   ├── config.yaml
│   ├── description.md
│   ├── dropped_strains.txt
│   ├── include_strains_N450.txt
│   ├── include_strains_genome.txt
│   ├── measles_reference_N450.fasta
│   ├── measles_reference_N450.gb
│   └── measles_reference_genome.gb
├── example_data
│   ├── metadata.tsv
│   └── sequences.fasta
├── results
│   ├── N450
│   └── genome
└── rules
    ├── annotate_phylogeny.smk
    ├── construct_phylogeny.smk
    ├── export.smk
    ├── prepare_sequences.smk
    └── prepare_sequences_N450.smk
```