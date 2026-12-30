# NWB Convert Skill

[nwb-convert](https://github.com/NeurodataWithoutBorders/nwb-skills#nwb-convert) is a skill for [Claude Code](https://code.claude.com/docs/en/overview), an AI coding agent. It guides you through converting your data to NWB and publishing it on DANDI. The skill is maintained in the [NeurodataWithoutBorders/nwb-skills](https://github.com/NeurodataWithoutBorders/nwb-skills) repository.

## Overview

You describe your experiment and point the agent to your data. The agent then works with you to:

- Inspect your files and identify their formats
- Collect the metadata that NWB and DANDI require
- Plan how to align data streams in time
- Write a conversion repository that uses [NeuroConv](./neuroconv.md) and [PyNWB](./pynwb-matnwb.md)
- Validate the NWB files with [NWB Inspector](https://nwbinspector.readthedocs.io/)
- Upload the files to DANDI and fill in the Dandiset metadata

## Getting Started with nwb-convert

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

## When to Use nwb-convert

nwb-convert is ideal for:

- Experiments that combine several data streams, such as electrophysiology and behavior
- Custom or lab-specific file formats that need their own conversion code
- Users who want help writing Python conversion code

For common formats and a graphical interface, consider [NWB GUIDE](./nwb-guide.md).

!!! warning "Review the results"
    AI agents can make mistakes. Before you upload, check the generated code, the metadata, and the converted files against your source data. Try the upload on the [DANDI Sandbox](https://sandbox.dandiarchive.org) first.

!!! note "Data privacy"
    Claude Code runs on your computer, but the file contents that it reads are sent to the AI model provider. Check your institution's policies before you use it with sensitive data, such as data from human participants.
