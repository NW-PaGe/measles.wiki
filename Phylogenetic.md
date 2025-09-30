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

The main feature of this particular build is the state-focused subsampling scheme, which is geared towards local outbreak investigation. Running `nextstrain build . --configfile build-configs/state_focused/config.yaml`, runs the workflow with a set of sequences that are selected according to the custom configuration in `build-configs/state_focused/config.yaml`. These are easily adaptable to other jurisdictions of interest depending on the aims of the user; however, note that the highest level yaml item **must** be called `custom_subsample`.
```
custom_rules:
    - build-configs/state_focused/copy_from_ingest.smk
custom_subsample:
    genome:
        samples:
            state:
                query: division == "Washington"
                max_sequences: 2000
                min_length: 5000
                min_date: "1950"
                exclude:
                    - defaults/dropped_strains.txt
            continental:
                query: division != "Washington" & region == "North America"
                max_sequences: 2000
                min_length: 5000
                min_date: "1950"
                exclude:
                    - defaults/dropped_strains.txt
            global:
                query: region != "North America"
                max_sequences: 2000
                min_length: 5000
                min_date: "1950"
                include:
                    - defaults/include_strains_genome.txt
                exclude:
                    - defaults/dropped_strains.txt
    N450:
        samples:
            state:
                query: division == "Washington"
                max_sequences: 2000
                min_date: "1950"
                min_length: 400
                exclude:
                    - defaults/dropped_strains.txt                
            continental:
                query: division != "Washington" & region == "North America"
                max_sequences: 2000
                min_date: "1950"
                min_length: 400
                exclude:
                    - defaults/dropped_strains.txt
            global:
                query: region != "North America"
                max_sequences: 2000
                min_date: "1950"
                min_length: 400
                exclude:
                    - defaults/dropped_strains.txt
                include:
                    - defaults/include_strains_N450.txt
```

Key parameters that might need to be adjusted per locale include:

`division: "Washington"` -adjust to your state. Be mindful of capitalization.

`sequences_per_group` -adjust these figures to include more or less sequences per group.