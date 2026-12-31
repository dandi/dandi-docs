# NWB Convert Skill

[nwb-convert](https://github.com/NeurodataWithoutBorders/nwb-skills#nwb-convert) is a skill for AI coding agents: a set of instructions that an agent follows to guide you through converting your data to NWB and publishing it on DANDI. The skill is maintained in the [NeurodataWithoutBorders/nwb-skills](https://github.com/NeurodataWithoutBorders/nwb-skills) repository.

!!! warning "Requires a strong understanding of the NWB standard"
    An AI agent can quickly produce files that look correct and pass validation but misrepresent your data. Good results depend on how well you understand the meaning, requirements, and structure of the [NWB standard](../../../getting-started/data-standards/nwb.md).

    An agent can take shortcuts like these without asking you:

    - Storing a voltage recording as a generic `TimeSeries` instead of an `ElectricalSeries`, which leaves out the electrodes and their metadata
    - Making up a value, such as a gain or a conversion factor, so that the conversion runs

    Before you upload, check the generated code, the metadata, and the converted files against your source data.

    [NWB GUIDE](./nwb-guide.md) takes a different approach. It walks you through what the standard requires, and it converts supported formats with existing, tested code. If you are new to NWB, start there or [reach out to us for help](https://github.com/dandi/helpdesk/discussions).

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

nwb-convert works with any AI agent that supports [Agent Skills](https://agentskills.io/clients). Choose your setup:

=== "Claude Code"

    1. Install [Claude Code](https://code.claude.com/docs/en/setup).

    2. In Claude Code, install the NWB skills:

        ```
        /plugin install nwb-skills --marketplace NeurodataWithoutBorders/nwb-skills
        ```

    3. Start the skill with the path to your data:

        ```
        /nwb-convert /path/to/your/data
        ```

=== "Claude on the web"

    A web session runs on a remote computer. Its [disk space is limited](https://code.claude.com/docs/en/cloud-environments#resource-limits), so a large dataset may not fit all at once.

    1. Go to [claude.ai/customize/plugins](https://claude.ai/customize/plugins), select **Add > Add marketplace**, and enter `NeurodataWithoutBorders/nwb-skills`. Then add the `nwb-skills` plugin.

    2. Start a new session at [claude.ai/code](https://claude.ai/code).

    3. Give the web session access to your data. For a small recording session, you may be able to simply attach the files directly. The web session cannot open other files on your computer unless you [connect a folder](https://code.claude.com/docs/en/claude-code-on-the-web#use-a-folder-on-your-computer-from-a-cloud-session) through the Claude desktop app.

    4. To upload to DANDI from the session, [allow the domains](https://code.claude.com/docs/en/cloud-environments#allow-specific-domains) `api.dandiarchive.org` and `dandiarchive.s3.amazonaws.com` (Claude should prompt you for this when the time comes).

    5. Start the skill with the path to your data:

        ```
        /nwb-convert /path/to/your/data
        ```

=== "Codex"

    1. Install [Codex](https://github.com/openai/codex).

    2. In a terminal, install the NWB skills:

        ```bash
        codex plugin marketplace add NeurodataWithoutBorders/nwb-skills
        codex plugin add nwb-skills@nwb-skills
        ```

    3. Start Codex, and then start the skill with the path to your data. Codex uses `$` instead of `/` for skills:

        ```
        $nwb-convert /path/to/your/data
        ```

=== "Other"

    1. Install an agent that supports [Agent Skills](https://agentskills.io/clients).

    2. In the folder where you will work on the conversion, install the skill with [Agent Package Manager (APM)](https://microsoft.github.io/apm/):

        ```bash
        pip install apm-cli
        apm install NeurodataWithoutBorders/nwb-skills/nwb-convert --target agent-skills
        ```

    3. Start your agent in that folder, and then start the skill with the path to your data:

        ```
        /nwb-convert /path/to/your/data
        ```

## When to Use nwb-convert

nwb-convert is ideal for users who know the NWB standard well and:

- Have experiments that combine several data streams, such as electrophysiology and behavior
- Have custom or lab-specific file formats that need their own conversion code
- Want help writing Python conversion code

For common formats, a graphical interface, or a first conversion to NWB, consider [NWB GUIDE](./nwb-guide.md).

!!! note "Data privacy"
    Most AI agents send the contents of the files that they read to an AI model provider, even when the agent itself runs on your computer. Check your institution's policies before you use one with sensitive data, such as data from human participants. Running local models in a sandbox, for example with [Ollama](https://ollama.com), is a common way to avoid the need for a remote service.
