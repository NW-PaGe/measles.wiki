Ingest Workflow details here.

```
.
├── README.md
├── Snakefile
├── benchmarks
│   ├── curate.txt
│   ├── extract_ncbi_dataset_sequences.txt
│   ├── fetch_ncbi_dataset_package.txt
│   ├── format_ncbi_dataset_report.txt
│   ├── format_ncbi_datasets_ndjson.txt
│   ├── get_nextclade_dataset.txt
│   ├── join_metadata_and_nextclade.txt
│   ├── nextclade_metadata.txt
│   └── run_nextclade.txt
├── bin
│   └── parse-measles-genotype-names.py
├── build-configs
│   ├── ci
│   └── nextstrain-automation
├── data
│   ├── all_metadata.tsv
│   ├── ncbi.ndjson
│   ├── ncbi_dataset_sequences.fasta.fxi
│   ├── nextclade_data
│   └── subset_metadata.tsv
├── defaults
│   ├── annotations.tsv
│   ├── config.yaml
│   └── geolocation_rules.tsv
├── example_data
│   └── ncbi_dataset.zip
├── logs
│   ├── curate.txt
│   ├── extract_ncbi_dataset_sequences.txt
│   ├── fetch_ncbi_dataset_package.txt
│   ├── format_ncbi_dataset_report.txt
│   ├── format_ncbi_datasets_ndjson.txt
│   ├── get_nextclade_dataset.txt
│   ├── join_metadata_and_nextclade.txt
│   ├── nextclade_metadata.txt
│   └── run_nextclade.txt
├── results
│   ├── alignment.fasta
│   ├── metadata.tsv
│   ├── nextclade.tsv
│   ├── sequences.fasta
│   ├── translations
│   └── translations.zip
└── rules
    ├── curate.smk
    ├── fetch_from_ncbi.smk
    └── nextclade.smk
```