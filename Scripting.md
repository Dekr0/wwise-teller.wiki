# Scripting

## Overview

- Since Wwise Teller is still at early stage of development, and there's still a 
lot for me to learn about how Wwise work under the hood, I don't want to settle 
down with an API / interface for scripting with numerous of unknowns.
- At the current stage, Wwise Teller provides a naive implementation on scripting 
using a conjunctions of JSON and CSV files. 
- Scripting is modeled as an automation pipeline. An automation pipeline can 
consists of multiple stages. 
- Each stage can perform a specific type of modification to a sound bank. For 
example, modifiying basic properties based on provided IDs of Actor Mixer Hierarchy 
objects.
- For a particular stage that use a particular type of modification, it needs to 
accept a file that defines how the modification will run. Some types of modification 
use JSON file format, and others use CSV file format.
- At the end of a automation pipeline, the modified sound bank can be saved to 
particular location using a specific integration. 
- The provided integration determine how the modified sound bank will be saved. 
For example, the modified sound bank will be packed into Unreal engine asset in 
the file format of `.pak`.
```
// An visual example of an automation pipeline

| input: sound_bank_a | -> | modification_type_a | -> | modification_type_b | -> | output: asset_with_sound_bank_a.pak |
```
- Some stages in the automation can be ran in concurrent if they're independent each other.
```
// An visual example of an automation pipeline

| input: sound_bank_a | -> | modification_type_a | -> | modification_type_b |  - combine -> | output: asset_with_sound_bank_a.pak |
                                                   |                                ^
                                                   |                                |
                                                   -> | modification_type_c | ------>
```

## Processor Specification File

- Processor Specification File is used to define how you want to construct your 
automation pipelines.
- Here's an example
```json
{
    "version": 0,
    "pipelines": [
        {
            "banksWorkspace": "D:/wwise-teller/banks",
            "scriptsWorkspace": "D:/wwise-teller/scripts/ar19",
            "banks": ["wep_ar19_liberator.bnk"],
                    "scripts": [
                {
                    "type": 0,
                    "script": "replace_echo_with_new_sources.json"
                },
                {
                    "type": 2,
                    "script": "modify_prop.json"
                },
                {
                    "type": 3,
                    "script": "add_new_sources_as_container.json"
                }
            ],
            "integration": 2,
            "output": "D:/codebase/wwise-teller/patch"
        }
    ]
}
```
- `pipelines` field defines different set of automation pipelines.

### Defining An Automation Pipeline

- Under construction
