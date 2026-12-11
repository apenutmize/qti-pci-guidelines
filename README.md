# QTI PCI generation guidelines

Instructions for generating QTI Portable Custom Interactions (PCIs) with LLM agents, covering both QTI 3 (PCI native) and QTI 2.2 (PCI as extension).

The instructions are in [PCI-GENERATION.md](PCI-GENERATION.md). Point your agent at this file, e.g. from your `CLAUDE.md` or `AGENTS.md`:

```markdown
Before generating or changing a PCI, read and follow PCI-GENERATION.md.
```

## What's covered

- Design questions before building: is a PCI needed, target platform and QTI version, interaction or tool, response type, scoring, process data
- Build rules: the PCI contract, self-contained packaging, accessibility, transparent scoring, configuration in authoring tools
- Dependencies, licensing and SBOMs
- LLM generation practices and typical failure modes
- Testing across players and platforms
- Review and definition of done

## Status

Draft, version 0.2.1. Feedback and contributions are welcome through issues and pull requests.

## License

© 2026 Apenutmize. Author: Mark Molenaar. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
