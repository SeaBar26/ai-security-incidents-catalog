# AI Security Incidents Catalog

A catalogued database of **112 AI security incidents, breaches, and AI-enabled hacks** from November 2025 onward, with analysis and defenses. Maintained by [Orakl](https://bvaluable.com/orakl), an AI news and security coverage outlet, and updated weekly.

AI did not invent new kinds of hacking. It industrialized the existing kinds: finding old bugs in core software in hours, turning patches into exploits in days, running intrusions at machine speed with stolen credentials, compromising the AI tools developers trust, and impersonating voices and faces well enough to move nine-figure sums. This catalog tracks the confirmed record, entry by entry, with sources.

## What's inside

- **[catalog.md](catalog.md)**: the full catalog. 112 events in five categories, each written at the level defenders need: what happened, what the AI component was, who was affected, and how it was sourced.
- **[events.csv](events.csv)**: a structured index of every event (id, category, title, CVEs) for filtering, dashboards, and research.
- **[analysis-and-defenses.md](analysis-and-defenses.md)**: the companion report. How these attacks are built, the controls that actually held up, incident response when AI is in the loop, and a 12 to 24 month outlook. It also keeps an assumptions register and a section on where the research came up empty or claims could not be verified.

## Categories

1. AI-discovered vulnerabilities
2. Supply chain compromises of AI tooling
3. AI-powered social engineering
4. Attacks on or through AI systems
5. AI-accelerated intrusion and ransomware operations

## Method

Every entry rests on public reporting: vendor advisories, CISA and FBI publications, and named research from firms and independent researchers. Unconfirmed claims are flagged as unconfirmed in the entry itself, and absences (attack types with no confirmed in-the-wild case) are reported as findings, not oversights. The catalog describes events for defense. It contains no operational instructions for carrying out attacks.

## Updates

Refreshed weekly as new incidents are confirmed. Orakl covers the biggest developments as they land:

- Orakl: https://bvaluable.com/orakl
- Instagram: https://www.instagram.com/orakl_ai

## Maintainer

Sean Barrite, Operations and Quality Assurance Manager and CISO, SKOR Systems platform.
GitHub: https://github.com/SeaBar26 · LinkedIn: https://www.linkedin.com/in/sean-barrite-942a532b9

## Star and cite

If this catalog helps your work, star the repo so other defenders can find it. To cite it:

> Barrite, S. (2026). *AI Security Incidents Catalog*. Orakl. https://github.com/SeaBar26/ai-security-incidents-catalog

Updated weekly; cite the release version you used.

## License

Catalog and report are shared under CC BY 4.0: use them, cite Orakl and link back to this repository. See [LICENSE.md](LICENSE.md).
