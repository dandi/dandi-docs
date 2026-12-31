# NWB Convert Skill

[nwb-convert](https://github.com/NeurodataWithoutBorders/nwb-skills#nwb-convert) is a skill for AI coding agents: a set of instructions that an agent follows to guide you through converting your data to NWB and publishing it on DANDI. The skill is maintained in the [NeurodataWithoutBorders/nwb-skills](https://github.com/NeurodataWithoutBorders/nwb-skills) repository.

!!! warning "Requires a strong understanding of the NWB standard"
    With nwb-convert, an AI agent writes new conversion code for your data, and AI agents can make mistakes that look correct. This is the main difference from [NWB GUIDE](./nwb-guide.md), which converts supported formats with existing, tested code.

    Validation does not catch every mistake: a file can pass and still contain wrong values or use the wrong NWB types. You need to know the [NWB standard](../../../getting-started/data-standards/nwb.md) and [DANDI's requirements](../../validating-files.md) well enough to find such mistakes yourself. Before you upload, check the generated code, the metadata, and the converted files against your source data.

    If you are new to NWB, start with NWB GUIDE or [reach out to us for help](https://github.com/dandi/helpdesk/discussions).

## Overview

You describe your experiment and point the agent to your data. The agent then works with you to:

- Inspect your files and identify their formats
- Collect the metadata that NWB and DANDI require
- Plan how to align data streams in time
- Write a conversion repository that uses [NeuroConv](./neuroconv.md) and [PyNWB](./pynwb-matnwb.md)
- Validate the NWB files with [NWB Inspector](https://nwbinspector.readthedocs.io/)
- Upload the files to DANDI
- Fill in the Dandiset metadata with the [dandiset-metadata](https://github.com/dandi/dandi-skills#dandiset-metadata) skill

## Getting Started with nwb-convert

1. Install an AI coding agent that supports [Agent Skills](https://agentskills.io/clients), if you do not have one.

2. Install the skill. [Agent Package Manager (APM)](https://microsoft.github.io/apm/) installs it for any compatible agent. Run these commands in the folder where you will work on the conversion:

    ```bash
    pip install apm-cli
    apm install NeurodataWithoutBorders/nwb-skills/nwb-convert --target agent-skills
    ```

    Some agents have their own way to install skills. For example, in Claude Code you can install the plugin instead:

    ```
    /plugin install nwb-skills --marketplace NeurodataWithoutBorders/nwb-skills
    ```

    See the [installation instructions](https://github.com/NeurodataWithoutBorders/nwb-skills#installation) for more options.

3. Start your agent in that folder, and ask it to use the skill on your data:

    ```
    Use the nwb-convert skill to convert the data in /path/to/your/data
    ```

## When to Use nwb-convert

nwb-convert is ideal for users who know the NWB standard well and:

- Have experiments that combine several data streams, such as electrophysiology and behavior
- Have custom or lab-specific file formats that need their own conversion code
- Want help writing Python conversion code

For common formats, a graphical interface, or a first conversion to NWB, consider [NWB GUIDE](./nwb-guide.md).

!!! note "Data privacy"
    Most AI agents send the contents of the files that they read to an AI model provider, even when the agent itself runs on your computer. Check your institution's policies before you use one with sensitive data, such as data from human participants.
