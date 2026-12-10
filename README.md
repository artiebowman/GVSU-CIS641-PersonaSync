<picture>
  <source media="(prefers-color-scheme: dark)" srcset="website/personasync-lockup-tm-dark.svg">
  <img src="website/personasync-lockup-tm.png" alt="PersonaSync" width="320">
</picture>

[![Project site](https://img.shields.io/badge/Project_site-artiebowman.github.io-4A3FD1?style=for-the-badge)](https://artiebowman.github.io/GVSU-CIS641-PersonaSync/)
[![Online demo](https://img.shields.io/badge/Online_demo-app.personasync.dev-4A3FD1?style=for-the-badge)](https://app.personasync.dev)
[![Requirements](https://img.shields.io/badge/Requirements-final-4A3FD1?style=for-the-badge)](docs/software_requirements_specification_final.md)

PersonaSync is an app that lets a user set up two things once and carry them into the AI tools they use: a persona, which is how they want AI to talk to them, and their context, which is who they are. I designed these as two separate packages, so a user can change one without changing the other. Nothing an AI suggests is saved until the user chooses to keep it.

PersonaSync is designed to have four parts: the web app, the local app, the browser extension and the online demo, a shared copy of the web app that anyone can try. The online demo is built and live at app.personasync.dev. The local app and the browser extension are designed, and their requirements are marked that way.

## Team Members and Roles

- [Artie Bowman](https://github.com/artiebowman/GVSU-CIS641-Bowman) (Project owner, analyst, developer and documentation)

## Prerequisites

The online demo needs a desktop web browser (tested in Google Chrome). There's nothing to install.

## Run Instructions

1. Open [app.personasync.dev](https://app.personasync.dev) in a desktop web browser.
2. If the demo has been idle, give it time to start up. A strip at the top of the page says the first reply can take 30 to 60 seconds.

PersonaSync runs as a hosted web app, deployed from a private repository.

## How to Use It

The online demo is shared, so please don't enter real details about yourself. Others can see what you add to My Context, which starts with sample goals.

1. **Read How It Works.** Open How It Works from the sidebar for a plain-language guide to how the two halves, persona and context, fit together.
2. **Make a persona in the Persona Builder.** Go back to the Home page and click the Persona Builder card. Tell it in a short chat how you want AI to talk to you. It drafts a persona with a name, instructions and a voice and tone line. Nothing saves until you keep it.
3. **Manage your personas on My Personas.** Edit a persona, set one as the default or choose no default. To add a template, open it, look it over and click Add. In the demo, personas are kept in your browser.
4. **Add goals in the Context Builder.** On the Home page, click the Context Builder card. Tell it what you're working toward. Each goal, background fact or note it finds shows up as a draft card, and nothing saves until you confirm it. For example, add a goal about running, then tell it you ran three times this week. A check-in card should show up for that goal.
5. **See your goals on My Context.** Each goal card shows its progress score next to its confidence label. Edit or delete a goal, or drag the cards to reorder them.
6. **Get a goal back from the Trash.** Deleted goals wait in the Trash, which shows how many days each one has left. Restore one, delete one permanently or clear them all.

The Use with AI page, the local app, the browser extension and data export are designed, not built yet. The [final requirements](docs/software_requirements_specification_final.md) mark each one that way.

## Project Documents

- [Final requirements](docs/software_requirements_specification_final.md): what PersonaSync shall do, the change management plan, traceability and links to every artifact
- [Final presentation slides](docs/Bowman_PersonaSync_final_slides.pdf), presented December 9, 2026
- [Midterm slides](docs/Bowman_PersonaSync_slides.pdf), presented October 28, 2026, and the [midterm requirements](docs/software_requirements_specification.md)
- [Project proposal](docs/proposal.md)
- [Diagrams and in-class work](artifacts/)
- [Project site](https://artiebowman.github.io/GVSU-CIS641-PersonaSync/)
- [PersonaSync's repository](https://github.com/artiebowman/personasync) is private, so visitors without access see a "not found" page. It holds the product code and the working design.

## Use of AI

I use AI tools to help draft, check and review. The decisions, the design and the final words are mine.

## License

PersonaSync™ is a product in development. © 2026 Artie Bowman. All rights reserved, including the PersonaSync name and mark. See [LICENSE](LICENSE).
