# NWB Convert Skill

[nwb-convert](https://github.com/NeurodataWithoutBorders/nwb-skills#nwb-convert) is a skill for AI coding agents. It guides you through converting your data to NWB and publishing it on DANDI. The skill is maintained in the [NeurodataWithoutBorders/nwb-skills](https://github.com/NeurodataWithoutBorders/nwb-skills) repository.

We develop and test nwb-convert with [Claude Code](https://code.claude.com/docs/en/overview), and we recommend the latest Claude Opus model. The skill uses the open [Agent Skills](https://agentskills.io) format, so you can install it in other agents, but we have not evaluated those setups. Results depend strongly on the model. In [our benchmark](https://github.com/catalystneuro/nwb-convert-benchmark-results), the same skill converted 40% of the sessions with Claude Opus 4.5 and 99% with Claude Opus 5.5.

!!! warning "Check the results before you upload"
    An AI agent can produce files that pass validation but misrepresent your data. You do not need to be an NWB expert, but you do need to know your data. Check that:

    - Each recording uses the right data type, such as `ElectricalSeries` for voltage recordings
    - Units, gains, and conversion factors come from your files or your equipment, and the values are plausible
    - Data streams are aligned correctly in time
    - Damaged or incomplete sessions were handled the way you want
    - The agent did not fill in metadata that you cannot confirm

    Try the upload on the [DANDI Sandbox](https://sandbox.dandiarchive.org) first. If you are unsure about any of these checks, [ask us for help](https://github.com/dandi/helpdesk/discussions).

## Overview

You describe your experiment and point the agent to your data. The agent then works with you to:

- Inspect your files and identify their formats
- Collect the metadata that NWB and DANDI require
- Plan how to align data streams in time
- Write a conversion repository that uses [NeuroConv](./neuroconv.md) and [PyNWB](./pynwb-matnwb.md)
- Validate the NWB files with [NWB Inspector](https://nwbinspector.readthedocs.io/)
- Upload the files to DANDI and fill in the Dandiset metadata

## Getting Started with nwb-convert

### Claude Code

1. Install [Claude Code](https://code.claude.com/docs/en/setup). It requires a paid Claude subscription, a Claude Console (API) account, or access through a supported cloud provider.

2. In Claude Code, add the NWB skills marketplace and install the skill:

    ```
    /plugin marketplace add NeurodataWithoutBorders/nwb-skills
    /plugin install nwb-convert@nwb-skills
    ```

3. Start the skill with the path to your data:

    ```
    /nwb-convert /path/to/your/data
    ```

### Other Agents

We have not evaluated nwb-convert with other agents or with models from other providers. To try one, choose an agent that supports [Agent Skills](https://agentskills.io/clients). Follow its instructions to install the `nwb-convert` folder from the [nwb-skills repository](https://github.com/NeurodataWithoutBorders/nwb-skills). Check the results with extra care.

## When to Use nwb-convert

nwb-convert is ideal for:

- Experiments that combine several data streams, such as electrophysiology and behavior
- Custom or lab-specific file formats that need their own conversion code
- Users who want help writing Python conversion code

For common formats and a graphical interface, consider [NWB GUIDE](./nwb-guide.md).

!!! note "Data privacy"
    Most AI agents send the contents of the files that they read to an AI model provider, even when the agent runs on your computer. Check your institution's policies before you use one with sensitive data, such as data from human participants.
