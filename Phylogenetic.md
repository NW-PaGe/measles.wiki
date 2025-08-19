This directory tree shows the locations of `config.yaml` files under `phylogenetic`. These files are associated with alternative workflows to run `nextstrain build . --configfile`, where `--configfile` is used to designate each alternative.

```
.
.
├── auspice
├── build-configs
│   ├── ci
│   │   └── config.yaml
│   ├── nextstrain-automation
│   │   └── config.yaml
│   └── state_focused
│       └── config.yaml
├── data
├── defaults
│   └── config.yaml
├── example_data
├── results
│   ├── N450
│   └── genome
└── rules
```
There are three build configurations under `build-configs`. The config under `nextstrain-automation` is used to update the Nextstrain team's pathogen repository, and won't be described here.

The `build-configs/ci/config.yaml` can be specified to run the phylogenetic workflow using just the smaller example dataset in `example_data/`. This is a great for testing your local computer's nextstrain setup. Run it using `nextstrain build . --configfile build-configs/ci/config.yaml`.

The main feature of this particular build is the state-focused subsampling scheme, which is geared towards local outbreak investigation. Running `nextstrain build . --configfile build-configs/state_focused/config.yaml`, runs the workflow with a set of sequences that are selected according to the custom rules in `build-configs/state_focused/state_focused_sampling.smk`. This snakemake file is specified in the first few lines of the `config.yaml`:
```
custom_rules:
  - build-configs/state_focused/state_focused_sampling.smk
tiers:
    division: "Washington"
    continental: "North America"
filter:
    group_by_state: "division year"
    group_by_continental: "country year"
    group_by_global: "year"
    sequences_per_group_state: 20
    sequences_per_group_continental: 20
    sequences_per_group_global: 20
    min_date: 1950
    min_length: 5000
filter_N450:
    group_by_state: "division year"
    group_by_continental: "country year"
    group_by_global: "year"
    sequences_per_group_state: 20
    sequences_per_group_continental: 20
    sequences_per_group_global: 20
    min_date: 1950
    min_length: 400
```

Key parameters that might need to be adjusted per locale include:

`division: "Washington"` -adjust to your state. Be mindful of capitalization.

`sequences_per_group` -adjust these figures to include more or less sequences per group.