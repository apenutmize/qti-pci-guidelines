---
title: Instructions for generating QTI PCIs
version: 0.2.1
status: draft
date: 2026-12-11
author: Mark Molenaar
publisher: Apenutmize
license: CC-BY-4.0
applies_to: [QTI 3, QTI 2.2]
audience: LLM agents and developers
---

# Instructions: generating QTI PCIs

Read this before generating or changing a Portable Custom Interaction (PCI). Follow the steps in order. If a step can't be completed, stop and ask.

These instructions cover both QTI 3 and QTI 2.2 PCIs. In QTI 2.2, PCI is an extension (defined in the separate PCI v1.0 specification); in QTI 3, PCI is a native component of the specification. Which one applies depends on the target platform (see step 1.2).

## 1. Answer the design questions first

Do not write code until these are answered and recorded in the PCI's `README.md`.

1. **Is a PCI needed at all?** Work through the decision ladder and record each answer
   - Can a standard QTI interaction do it (incl. composites)? → use it
   - Can the item be redesigned so a standard interaction works? → redesign
   - Can an existing PCI be reused or extended? Check open libraries such as the [Cito PCI library](https://pci.citolab.nl/#/pcis), your organisation's own PCIs and vendor catalogs → reuse
   - Only then build a new PCI
2. **Which target platform(s)?**
   - Identify the main target platform and the QTI version it uses for PCIs: QTI 3 (PCI native) or QTI 2.2 (PCI as extension), e.g. use QTI 2.2 PCIs for TAO Community Edition
   - Take the current limitations and preferences of the target players into account: supported PCI features, module loading, styling, PNP/accessibility support, response cardinalities
   - If several platforms must be supported, decide whether to produce packages for both QTI versions from one codebase (as the Cito PCI library does with QTI 3 and TAO downloads)
   - Record the targets; they determine the API version, packaging and which players to test in
3. **Interaction or tool?**
   - Does it elicit a response? If not, it's a student tool: deliver it as companion material, not bound to a response variable ([QTI 3 impl guide, companion materials](https://www.imsglobal.org/spec/qti/v3p0/impl#h.cog67s90rmps))
4. **What response?**
   - Choose the simplest base type that captures the construct: `boolean`, `integer`, `float`, `string`, `identifier`, `pair`, `directedPair`, `point`, `duration`, `file`, `uri`
   - Choose cardinality: `single`, `multiple`, `ordered`, `record` (record = named fields, harder to score with standard response processing)
   - Note: using `record` in PCIs is an open issue in the QTI documentation ([1EdTech/qti-documentation#18](https://github.com/1EdTech/qti-documentation/issues/18)); check its status and test record responses in every target player before relying on them
   - Check that the target players support the chosen base type and cardinality for PCIs
   - See the [QTI 3 information model](https://www.imsglobal.org/sites/default/files/spec/qti/v3/info/index.html)
5. **How is it scored?**
   - Automatic: standard response processing where the response type allows it
   - Manual or AI: response must be machine-readable and reviewable by humans
6. **Process data?**
   - Collect only with a stated purpose (research, diagnostics, validity evidence) and privacy/consent checked
   - Responses and outcomes: [QTI 3 Results Reporting](https://www.imsglobal.org/sites/default/files/spec/qti/v3/rr-bind/index.html)
   - Click streams and events: [1EdTech Caliper](https://www.imsglobal.org/spec/caliper/v1p2) or [IEEE 9274.1.1 xAPI](https://standards.ieee.org/ieee/9274.1.1/7321/), not QTI

## 2. Gather context

Before generating, load:
- The official [1EdTech Portable Custom Interactions documentation](https://www.imsglobal.org/assessment/interactions.html)
- For QTI 3 (PCI native): the PCI parts of the [QTI 3 Best Practices and Implementation Guide](https://www.imsglobal.org/spec/qti/v3p0/impl)
- For QTI 2.2 (PCI as extension): the [PCI v1.0 specification](https://www.imsglobal.org/sites/default/files/assessment/pciv1p0/pciv1p0.html) and the target platform's PCI documentation
- Documentation of the target players' PCI support and known limitations
- A known-good example PCI from the [Cito PCI library](https://pci.citolab.nl/#/pcis)
- The tspci scaffold ([Citolab tspci](https://github.com/Citolab/tspci))
- The design answers from step 1

## 3. Build rules

**Follow the contract**
- Implement the PCI API for the target QTI version (QTI 3 or QTI 2.2) exactly, as defined in the [official PCI documentation](https://www.imsglobal.org/assessment/interactions.html); no platform-specific hooks
- Return responses in the standard QTI response format with the declared base type and cardinality
- Keep state (restores the UI) separate from the response (what is scored)
- Expose configuration as declared properties; no hard-coded values

**Self-contained**
- Bundle all dependencies; no CDN or network calls at runtime
- Scope all CSS; create no globals; don't touch the host page
- Provide fallback content for players without PCI support

**Accessible by design**
- Target [WCAG 2.2](https://www.w3.org/TR/WCAG22/) AA
- Fully keyboard-operable with visible focus
- Semantic HTML first, ARIA only where needed
- Contrast, zoom/reflow, reduced motion
- Respect PNP/catalog settings where supported; if it can't be made accessible, document an alternative item

**Transparent scoring**
- Use standard response processing; keep scoring logic out of the PCI
- Alternatively, where scoring is too complex for response processing (e.g. evaluating mathematical expressions with a Computer Algebra System, CAS), let the PCI evaluate the response and return a coded result (e.g. an identifier such as `equivalent` or `not_equivalent`) that standard response processing then scores
  - Keep the raw response available alongside the code, so scoring can be audited and re-run
  - Document the coding scheme and the evaluation logic, and test it as part of the scoring tests
  - Check the licence of any CAS library against the allowed licences
- Write `docs/scoring.md` for psychometric review

**Configurable in authoring tools**
- Make every setting an item author may change a declared property (in QTI 3, a `data-` attribute on the PCI element), with a type, default and description; no settings hidden in code
- Describe how the PCI is configured and scored in a machine-readable descriptor, so an authoring system can build a configuration form from it
  - Example: Cito's `authoring.json`, the descriptor of its PCI Authoring Profile 1.0 (a Cito initiative, not yet submitted to 1EdTech), generated by [tspci](https://github.com/Citolab/tspci) from `config.json` and `package.json` (settings, response, scoring) and shipped in the package next to the PCI
  - Example: TAO's creator hook (`pciCreator.json`/`imsPciCreator.json` with a creator entry point), which provides authoring for the PCI inside TAO's item editor; this is code written against TAO's own API and not portable to other authoring tools
- Prefer a declarative descriptor over authoring code tied to one platform
- Make sure the item works with the default settings, without any authoring tool
- Test that settings changed in the authoring tool survive export and import and render correctly in the target players

> **Not yet standardised.** QTI 3 and PCI v1.0 standardise how a PCI is delivered, not how it is configured in an authoring environment. There is no 1EdTech standard for authoring descriptors yet; the Cito and TAO approaches above are implementation-specific. Defining a common approach is still to be done by the 1EdTech QTI/PCI workgroup; Cito's declarative descriptor could be a starting point. Until then, expect authoring support to differ per tool, and keep the descriptor alongside, not instead of, the declared properties.

## 4. Dependencies and licensing

- Use proven open-source components: mature, maintained, widely used
- Allowed licences (SPDX): `MIT`, `BSD-2-Clause`, `BSD-3-Clause`, `Apache-2.0`, `ISC`
- Not allowed without explicit approval: per-seat, per-domain or no-redistribution licences; copyleft (`GPL`, `AGPL`, `LGPL`)
- Don't reproduce code from licensed sources
- Keep dependencies few
- List every direct dependency (name, version, licence, purpose) in the README

**Software Bill of Materials (SBOM)**
- An SBOM is a machine-readable inventory of every component in the PCI: name, version, licence, supplier and package identifier (purl)
- Include transitive dependencies: a single npm package can pull in dozens of others, each with its own licence and vulnerabilities
- Use a standard format: [SPDX](https://spdx.dev) (ISO/IEC 5962) or [CycloneDX](https://cyclonedx.org)
- Generate it automatically in the build, never by hand, e.g. `npm sbom --sbom-format cyclonedx --omit dev` (dev dependencies aren't bundled) or the CycloneDX/SPDX tooling for your stack
- Generate it from the lockfile, so it matches exactly what is bundled
- Ship it with the PCI, e.g. `sbom.cdx.json` or `sbom.spdx.json` next to the module, so platforms and reviewers can verify a PCI on import
- Use it to:
  - Check every licence against the allowed list (automate this in CI and fail the build on violations)
  - Scan for known vulnerabilities (CVEs) and re-scan when new ones are published
  - Answer "which PCIs use library X?" when a library needs patching or replacing
- Regenerate on every release; the SBOM version must match the PCI version
- SBOMs are increasingly expected in procurement and regulation (e.g. the EU Cyber Resilience Act); check what applies to your context

## 5. Generate with an LLM

**Work in small steps**
1. Render
2. Response
3. State
4. Configuration
5. Accessibility

After each step: build, run tests, preview in a player. Fix before moving on. Keep each change small enough to review.

**Ground everything in the spec**
- Base API calls, element names and attributes on the official documentation loaded in step 2, not on memory
- If the spec is unclear or silent, stop and ask; don't invent APIs, attributes or response formats
- Treat code that "looks like" QTI but isn't in the spec as a defect

**Constrain the output**
- State the response type, allowed licences, allowed libraries and coding conventions explicitly
- Prefer no dependency over a new dependency; ask before adding one
- Don't introduce build tooling, frameworks or patterns beyond the scaffold without approval

**Close the loop**
- Use an agentic tool that can run the build, tests and a player preview, so errors surface immediately
- Read error output and test failures before changing code; fix root causes, not symptoms
- Run automated accessibility checks as part of the loop, then confirm manually with keyboard and a screen reader

**Write tests and docs alongside code**
- Tests for render, response, state restore and configuration, ideally written before the step they cover
- `README.md` (design answers, configuration, dependencies, player results, limitations), `CHANGELOG.md`, SBOM

**Watch for typical LLM failure modes**
- Invented or outdated APIs and attributes
- Silently added dependencies, or code copied from licensed sources
- Unsafe patterns: `eval`, unsanitised `innerHTML` from configuration, network calls
- Accessibility that looks right (ARIA added) but doesn't work in practice
- Scoring logic drifting into the PCI unintentionally, instead of as a documented coded response
- Large rewrites when a small fix was asked for

**Keep it reproducible**
- Store prompts, design answers and context references in `prompts/`
- Record the tool and model used in the README
- When requirements change, update the design answers first, then regenerate or edit

## 6. Test

- Always test in the main target platform
- Test in at least two independent players for each target QTI version, e.g.
  - Cito player (QTI 3), available through the [Cito PCI library](https://pci.citolab.nl/#/pcis)
  - [amp-up.io QTI 3 player](https://github.com/amp-up-io/qti3-item-player) (QTI 3)
- For pilots and larger-scale experiments: [TAO](https://www.taotesting.com) Community Edition
  - TAO Community Edition is QTI 2.2 based: PCIs need a TAO-specific package (the Cito PCI library offers TAO downloads)
  - TAO Starter (the freemium version) includes the new TAO Studio authoring component, which supports QTI 3 but not (yet) PCIs
- Record results per player (pass/fail/partial, notes) in the README
- Certified players are a good baseline, but certification covers the player, not your PCI: see the [1EdTech certified products directory](https://site.imsglobal.org/certifications) and [QTI 3 conformance](https://www.imsglobal.org/spec/qti/v3p0/conf/)

## 7. Hand over for review

- Set status to `draft` until a human has reviewed: accessibility, security, dependencies, licences, scoring, code
- Summarise for the reviewer what was generated, what was tested, and what is uncertain
- No blind merges: a human approves every change
- Never use confidential items, candidate data or credentials in prompts, and check your organisation's policy on which LLM services may be used

## Definition of done

- [ ] Design questions answered and recorded, incl. target platform(s) and QTI version
- [ ] Works in the main target platform and in 2+ players
- [ ] Accessibility checks pass, limitations documented
- [ ] Scoring documented and reviewed
- [ ] All author settings declared as properties; authoring descriptor included where the target authoring tool supports one
- [ ] All dependency licences allowed; SBOM generated from the lockfile, included and matching the PCI version
- [ ] Tests, README, changelog present
- [ ] Owner named, version set
- [ ] Human review recorded
- [ ] Optional: imports and runs in TAO Community Edition (QTI 2.2 package) for pilots

## Changelog

- **0.2.1** (2026-12-11): clarified status of Cito's PCI Authoring Profile
- **0.2.0** (2026-12-11): added configuration in authoring tools, incl. Cito and TAO approaches and the open standardisation gap
- **0.1.0** (2026-12-10): initial draft

## License

© 2026 Apenutmize. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
