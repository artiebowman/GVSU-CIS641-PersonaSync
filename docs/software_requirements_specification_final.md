# PersonaSync Software Requirements Specification

Last updated: December 2026

PersonaSync™ is a product in development. © 2026 Artie Bowman. All rights reserved, including the PersonaSync name and mark.

**Contents**

1. [Overview](#overview)
2. [Functional Requirements](#functional-requirements)
3. [Non-Functional Requirements](#non-functional-requirements)
4. [Change Management Plan](#change-management-plan)
5. [Traceability Links](#traceability-links)
6. [Software Artifacts](#software-artifacts)
7. [References](#references)

# Overview

**What PersonaSync is:** PersonaSync is an app that lets a user set up two things once and carry them into the AI tools they use: a persona, which is how they want AI to talk to them, and their context, which is who they are. I designed these as two separate packages, so a user can change one without changing the other. Nothing an AI suggests is saved until the user chooses to keep it.

PersonaSync has four parts: the web app, the local app, the browser extension and the online demo, a shared copy of the web app that anyone can try. The online demo is built. The local app and the browser extension are designed, and their requirements are marked that way.

**What this document is:** This document is the software requirements specification for PersonaSync, written for CIS 641, Systems Analysis and Design, at Grand Valley State University (Fall 2026). It lists what PersonaSync shall do and how well, which parts are built so far, the change management plan, traceability tables that tie each diagram to its requirements, and links to every design artifact.

# Software Requirements

PersonaSync's requirements come in two parts:

1. **Functional requirements** (FR) say what PersonaSync does and are grouped by feature.
2. **Non-functional requirements** (NFR) say how well PersonaSync works and are grouped by type: operational, performance, security, usability, reliability and compatibility.

Each requirement has an ID, one testable "shall" sentence and a status. When part of a feature works in the demo and part does not, it is split into two lines so each line has one status. Status labels and terms are explained [under Reading the Requirements](#reading-the-requirements), after the non-functional requirements. Sources are listed [under References, at the end](#references).

## Functional Requirements

### Personas

A persona is how the user wants AI to talk to them, saved with a name, a voice and tone line, and instructions, and kept on the [My Personas](https://app.personasync.dev/my-personas) page.

| ID | Requirement | Status |
| --- | --- | --- |
| FR1 | The web app shall save each persona with three parts: a name, a voice and tone line, and instructions for the AI. | works in demo |
| FR2 | The web app shall let the user write a new persona themselves in a blank form. | designed, not built |
| FR3 | The web app shall add a ready-made persona template to the user's personas only after they preview it and choose Add. | works in demo |
| FR4 | The Persona Builder shall turn a chat with the user into a persona draft with a name, a voice and tone line, and instructions. | works in demo |
| FR5 | The web app shall let the user edit a saved persona's name, voice and tone line, and instructions. | works in demo |
| FR6 | When the user refines a saved persona in the Persona Builder, the web app shall mark each part that differs from the saved version. | works in demo |
| FR7 | The web app shall let the user set one persona as their default. | works in demo |
| FR8 | The web app shall let the user choose no default persona. | works in demo |

### Context

Context is who the user is: their background, goals, milestones and notes, kept on the [My Context](https://app.personasync.dev/my-context) page.

| ID | Requirement | Status |
| --- | --- | --- |
| FR9 | The web app shall show My Context in four sections, in this order: Background, Goals, Milestones and Notes. | works in demo |
| FR10 | The web app shall let the user add a goal, background fact, milestone or note they type in themselves. | designed, not built |
| FR11 | The web app shall let the user edit a saved goal. | works in demo |
| FR12 | The web app shall let the user edit a saved background fact, milestone or note. | designed, not built |
| FR13 | The web app shall let the user log a check-in on a saved goal through a Context Builder check-in card. | works in demo |
| FR14 | The web app shall show each goal's progress score together with its confidence label. | works in demo |
| FR15 | The online demo shall start My Context with sample goals. | works in demo |

### AI Suggestion Review

An AI suggestion is a draft from a Builder or a connected tool. It waits until the user keeps, edits or dismisses it, so nothing is saved without their approval. PersonaSync flags any that need a closer look.

| ID | Requirement | Status |
| --- | --- | --- |
| FR16 | The Context Builder shall show each goal, background fact or note it suggests in a chat as a draft card. | works in demo |
| FR17 | The Context Builder shall show each milestone it suggests in a chat as a draft card. | designed, not built |
| FR18 | The system shall hold every AI suggestion in one waiting list until the user keeps, edits or dismisses it. | designed, not built |
| FR19 | The web app shall show, on each suggestion from a connected tool, which tool sent it. | designed, not built |
| FR20 | The web app shall show, on each suggestion from a connected tool, what it would change. | designed, not built |
| FR21 | The system shall flag any suggestion that includes an instruction to an AI. | designed, not built |
| FR22 | The system shall flag every suggestion past the 10th from one connected tool in one session. | designed, not built |
| FR23 | When the user mutes the flag on suggestions past the 10th, the system shall stop that flag for the rest of the session. | designed, not built |
| FR24 | The system shall flag any suggestion that changes a value the user has already saved. | designed, not built |
| FR25 | Neither Builder shall save a draft to the user's personas or context until the user keeps it. | works in demo |
| FR26 | When the user keeps a Context Builder draft that changes a goal they already have, the web app shall update that goal instead of adding a new one. | designed, not built |
| FR27 | The web app shall mark every saved context item that an AI drafted. | designed, not built |
| FR28 | The system shall keep the AI-drafted mark on a context item after the user keeps or edits it. | designed, not built |
| FR29 | The system shall never let a suggestion still waiting for review reach an AI tool or a connected tool. | designed, not built |

### Use with AI

Use with AI is how the user takes a persona and their context into an AI tool: they copy it from the Use with AI page, or the browser extension puts it in the AI tool's message box for them.

| ID | Requirement | Status |
| --- | --- | --- |
| FR30 | On the Use with AI page, the web app shall turn the persona the user picks into text they can copy for the AI tool they pick. | designed, not built |
| FR31 | The system shall add the user's context to the text for an AI tool only if the user turns it on. | designed, not built |
| FR32 | The browser extension shall detect which supported AI tool (Claude, ChatGPT, Gemini or Grok) is open in the active browser tab. | designed, not built (extension) |
| FR33 | The browser extension shall show the name of the detected AI tool in its window. | designed, not built (extension) |
| FR34 | When a supported AI tool is detected, the browser extension shall show a persona picker with the user's saved personas and a "None" choice. | designed, not built (extension) |
| FR35 | The browser extension shall list the user's default persona first in the persona picker. | designed, not built (extension) |
| FR36 | When the user confirms a persona, the system shall shape it into the detected AI tool's delivery format. | designed, not built (extension) |
| FR37 | The system shall trim the shaped text to fit the detected AI tool's character limit, as set in that tool's delivery format. | designed, not built (extension) |
| FR38 | The browser extension shall insert the shaped text into the AI tool's message box. | designed, not built (extension) |
| FR39 | The browser extension shall never press the AI tool's send button for the user. | designed, not built (extension) |
| FR40 | If inserting fails, the browser extension shall copy the shaped text to the clipboard. | designed, not built (extension) |
| FR41 | If inserting fails, the browser extension shall show a message telling the user to paste the copied text. | designed, not built (extension) |
| FR42 | The web app shall let the user go back to the previous version of any AI tool's delivery format. | designed, not built |

### Privacy and Connections

A connected tool is one the user connects to PersonaSync so it can read their context. The user chooses what each tool can see, can stop any of them and can hide context items from every reader. A sharing log records each read, plus every delivery and copy to an AI tool.

| ID | Requirement | Status |
| --- | --- | --- |
| FR43 | The web app shall let the user connect a tool so it can read their context. | designed, not built |
| FR44 | The system shall let a connected tool read the user's context but never change it directly. | designed, not built |
| FR45 | The web app shall show a permissions page that lists each connected tool and what it can see. | designed, not built |
| FR46 | The web app shall let the user choose which parts of their context each connected tool can see. | designed, not built |
| FR47 | The web app shall let the user stop any connected tool from reading their context from then on. | designed, not built |
| FR48 | The web app shall let the user hide a context item, or a single field of one, from every reader and unhide it later. | designed, not built |
| FR49 | When the browser extension makes a delivery, the system shall add one sharing log entry with the persona, context items and any personal info sent, the AI tool, and the date and time. | designed, not built (extension) |
| FR50 | When the user copies text from the Use with AI page, the system shall add one sharing log entry with the persona and context items copied, the AI tool, and the date and time. | designed, not built |
| FR51 | When a connected tool reads the user's context, the system shall add one sharing log entry with the tool, the items it read, and the date and time. | designed, not built |
| FR52 | The web app shall show the user their sharing log. | designed, not built |

### Data Controls

The user's data is their personas, context and personal info. Deleted personas and context items wait in the [Trash](https://app.personasync.dev/trash) for 30 days, so the user can restore them. The user can export their personas and context, load an export back in, turn the hosted copy on or off and sync their personal info on its own switch. Deleting everything at once removes all of it for good.

| ID | Requirement | Status |
| --- | --- | --- |
| FR53 | When the user deletes a goal, the system shall move it to the Trash. | works in demo |
| FR54 | When the user deletes a persona, background fact, milestone or note, the system shall move it to the Trash. | designed, not built |
| FR55 | The web app shall let the user restore a goal from the Trash. | works in demo |
| FR56 | The web app shall let the user restore a persona, background fact, milestone or note from the Trash. | designed, not built |
| FR57 | The web app shall let the user remove goals from the Trash for good, one at a time or all at once. | works in demo |
| FR58 | The web app shall let the user remove personas, background facts, milestones or notes from the Trash for good, one at a time or all at once. | designed, not built |
| FR59 | The web app shall let the user export all of their personas and context. | designed, not built |
| FR60 | The web app shall let the user run the export on a schedule to a drive or folder they pick. | designed, not built |
| FR61 | The web app shall let the user load an export file back in. | designed, not built |
| FR62 | The web app shall let the user turn the hosted copy of their personas and context on or off with one switch. | designed, not built |
| FR63 | When the user turns the hosted copy off and confirms one "are you sure?" step, the system shall remove their personas and context from the hosted server. | designed, not built |
| FR64 | The web app shall let the user enter and change their personal info on its own page. | designed, not built |
| FR65 | The web app shall let the user turn syncing of their personal info between devices on or off with its own switch, separate from the hosted copy. | designed, not built |
| FR66 | The browser extension shall include the user's personal info in a delivery only when the user picks it for that one delivery. | designed, not built (extension) |
| FR67 | When the user chooses to remove their personal info and confirms one "are you sure?" step, the system shall remove it without moving it to the Trash. | designed, not built |
| FR68 | When the user chooses to clear the sample goals, the system shall remove them and keep everything the user added. | designed, not built |
| FR69 | When the user chooses to delete everything and confirms, the system shall remove all of their personas, context and personal info for good, including the hosted copy and any synced personal info, without moving them to the Trash. | designed, not built |
| FR70 | The system shall confirm a delete-all request with the user's password, or with the user typing "delete" if they are not signed in. | designed, not built |

## Non-Functional Requirements

### Operational

Operational is where PersonaSync runs: the online demo and the web app in a web browser, the local app on the user's computer and the browser extension. The local app keeps the user's personas and context, called the home copy, wherever they choose.

| ID | Requirement | Status |
| --- | --- | --- |
| NFR1 | The online demo shall run in a desktop web browser without the user installing any software. | works in demo |
| NFR2 | The local app shall start on the user's computer with one command. | designed, not built |
| NFR3 | The local app shall open the user's home copy without asking them to sign in. | designed, not built |
| NFR4 | The local app shall keep the user's home copy in the place the user chooses: the computer, an external drive or a network folder. | designed, not built |
| NFR5 | The system shall answer a connected tool's reads only from the local app. | designed, not built |
| NFR6 | The browser extension shall install by hand, without an app store. | designed, not built (extension) |
| NFR7 | The browser extension shall run in the latest two major versions of Chrome. | designed, not built (extension) |
| NFR8 | The browser extension shall need no software other than the browser, the extension and the local app. | designed, not built (extension) |

### Performance

Performance is how fast PersonaSync responds when the user opens a page or an AI tool, sends a Builder a message or makes a delivery. The online demo warns the user when a first response may be slow.

| ID | Requirement | Status |
| --- | --- | --- |
| NFR9 | The web app shall show a page's heading and its list within 2.5 seconds of the user opening that page, in at least 9 of 10 tries, except for the first page after the local app starts or after the online demo has been idle. | designed, not built |
| NFR10 | The Persona Builder and the Context Builder shall show the full reply within 10 seconds of the user sending a message, in at least 9 of 10 tries, except for the first reply after the online demo has been idle. | designed, not built |
| NFR11 | The browser extension shall detect the active AI tool within 2 seconds of the AI tool's page loading or changing, or the user opening the extension, in at least 9 of 10 tries. | designed, not built (extension) |
| NFR12 | The browser extension shall put a persona and context of up to 4,000 characters into the AI tool's message box within 3 seconds of the user confirming, in at least 9 of 10 tries. | designed, not built (extension) |
| NFR13 | The online demo shall show a notice that the first response after it has been idle can take up to 60 seconds. | works in demo |

### Security

Security is who can see the user's data and what the browser extension can read. Only the user and the readers they allow get their context, and personal info stays out unless the user includes it. The hosted copy is designed to be locked with a key only the user holds.

| ID | Requirement | Status |
| --- | --- | --- |
| NFR14 | The system shall share the user's context only with readers the user has allowed, and only the parts each one is allowed to see. | designed, not built |
| NFR15 | The system shall leave every item in the Trash out of everything a reader gets. | designed, not built |
| NFR16 | The system shall leave the user's personal info out of everything a reader gets, unless the user includes it in one delivery to an AI tool. | designed, not built |
| NFR17 | The system shall put the user's personal info into an export file only when the user locks the file with a password they set. | designed, not built |
| NFR18 | The system shall keep the user's personal info out of the hosted copy. | designed, not built |
| NFR19 | The system shall lock the hosted copy with a key that only the user holds. | designed, not built |
| NFR20 | The system shall lock the user's synced personal info so the hosted server cannot read it. | designed, not built |
| NFR21 | The Persona Builder shall never receive the user's context or any persona other than the one being refined. | works in demo |
| NFR22 | The Persona Builder and the Context Builder shall show a line naming the Builders' AI provider that receives what the user types. | works in demo |
| NFR23 | Every page of the online demo shall show a notice that it is a shared demo and ask the user not to enter real details about themselves. | works in demo |
| NFR24 | The browser extension shall read the AI tool's message box only when the user asks. | designed, not built (extension) |
| NFR25 | The browser extension shall read only the AI tool's message box and the page address. | designed, not built (extension) |
| NFR26 | The browser extension shall see web addresses only on the supported AI tools' websites, unless the user turns on the "allow all sites" setting, which is off by default and asks the browser for permission once when turned on. | designed, not built (extension) |

### Usability

Usability is how easy PersonaSync is to learn and use. Its key screens are designed to meet the Web Content Accessibility Guidelines, and most first-time users should be able to set up the browser extension and make a delivery on their own.

| ID | Requirement | Status |
| --- | --- | --- |
| NFR27 | The web app's key screens shall meet the Web Content Accessibility Guidelines (WCAG) 2.2 at level AA. | designed, not built |
| NFR28 | The browser extension's window shall meet the Web Content Accessibility Guidelines (WCAG) 2.2 at level AA. | designed, not built (extension) |
| NFR29 | The Persona Builder and the Context Builder shall show a waiting sign while a reply is being written. | works in demo |
| NFR30 | When the online demo reaches a usage limit, the Persona Builder and the Context Builder shall show a message that says a limit was reached and what the user can do next. | works in demo |
| NFR31 | The browser extension shall let at least 4 of 5 first-time users install it and connect it to the local app in 5 minutes or less. | designed, not built (extension) |
| NFR32 | The browser extension shall let at least 4 of 5 first-time users pick a persona and make a first delivery in 3 minutes or less. | designed, not built (extension) |
| NFR33 | Every pop-up the browser extension shows shall close with one click or the Escape key. | designed, not built (extension) |
| NFR34 | The browser extension shall leave focus on what the user is typing whenever it shows a pop-up. | designed, not built (extension) |

### Reliability

Reliability is how PersonaSync keeps the user's data correct and safe, even when something goes wrong, like a folder it cannot reach or a Builder that runs too long. PersonaSync then tells the user what happened.

| ID | Requirement | Status |
| --- | --- | --- |
| NFR35 | If the place the user chose for their home copy cannot be reached, the local app shall stop reading and writing the user's home copy until it can. | designed, not built |
| NFR36 | If the place the user chose for their home copy cannot be reached, the local app shall tell the user. | designed, not built |
| NFR37 | When two of the user's devices change the same persona, context item or personal info, the system shall keep the latest change and hold the other change under "Needs attention." | designed, not built |
| NFR38 | The local app shall remove for good every item that has been in the Trash more than 30 days, each time it opens the home copy. | designed, not built |
| NFR39 | When the user restores a goal from the Trash, the system shall keep every note and milestone linked to it. | designed, not built |
| NFR40 | The Persona Builder and the Context Builder shall stop working on a message when they reach the step limit. | works in demo |
| NFR41 | When a Builder stops at the step limit, that Builder shall show a note saying so. | works in demo |
| NFR42 | If the browser extension cannot reach the local app, it shall show a note saying so. | designed, not built (extension) |

### Compatibility

Compatibility is what PersonaSync works with: macOS, Claude through the Model Context Protocol (MCP) and the supported AI tools' websites.

| ID | Requirement | Status |
| --- | --- | --- |
| NFR43 | The local app shall run on macOS 14 or later. | designed, not built |
| NFR44 | The system shall let Claude read the user's context through the Model Context Protocol (MCP), an open standard for connecting tools to AI. | designed, not built |
| NFR45 | The browser extension shall deliver a persona and context on Claude's website. | designed, not built (extension) |
| NFR46 | The browser extension shall deliver a persona and context on ChatGPT's, Gemini's and Grok's websites. | planned |
| NFR47 | The browser extension shall handle each supported AI tool's website separately, so a fix for one does not change delivery on the others. | designed, not built (extension) |

## Reading the Requirements

This part explains the status labels and the terms the requirements use.

### Status

The Status column says how far each requirement is built as of the last update at the top of this document. PersonaSync is being rebuilt from these requirements while the online demo stays up. Some requirements work in the demo but are not in the new build yet. Each requirement's status is one of these four labels:

| Label | Meaning |
| --- | --- |
| **works in demo** | In the online demo now. |
| **designed, not built** | In the design, not built yet. |
| **designed, not built (extension)** | In the design, not built yet. Part of the browser extension, which is a stretch goal. |
| **planned** | Not designed yet. For a later version. |

### Definitions

| Term | Meaning |
| --- | --- |
| **AI suggestion** | A draft from a Builder or a connected tool that waits until the user keeps, edits or dismisses it. |
| **AI tool** and **supported AI tools** | An AI tool is any AI chat the user works in. The supported AI tools are Claude, ChatGPT, Gemini and Grok. Detection covers all four; delivery covers Claude first, and the others are planned. |
| **browser extension** | The Chrome add-on that puts a persona and context into an AI tool's message box. |
| **Builders' AI provider** | The outside AI service the Persona Builder and Context Builder send the user's messages to. |
| **connected tool** | A tool the user connects so it can read their context and suggest changes to it. |
| **context** | Who the user is: their background, goals, milestones and notes. |
| **delivery** | The browser extension putting a persona and context into an AI tool's message box, or onto the clipboard when inserting fails. |
| **delivery format** | The way PersonaSync shapes a persona and context for one AI tool. Each one is versioned, so the user can go back to the previous version. |
| **Demo Mode pill** | The label on every page of the online demo that says it is the demo. |
| **flag** | A mark on a suggestion that asks the user to look closer before keeping it. |
| **home copy** | The user's personas and context, kept by the local app in the place the user chooses. Personal info is kept separately, always on the computer itself. |
| **hosted copy** | A copy of the user's personas and context on a hosted server, made when the user turns it on. |
| **instruction to an AI** | Text in a suggestion that tells an AI what to do. |
| **key screens** | The Demo Mode pill, the Use with AI page's persona picker and preview, the draft cards and the notices. |
| **local app** | The app on the user's computer that keeps their personas, context and personal info and serves the web app. |
| **Needs attention** | The list in the app where the other change waits when two of the user's devices change the same item. |
| **new build** | The version of PersonaSync being built from these requirements. It is designed to replace the online demo. |
| **online demo** | The shared demo site, with sample data, that anyone can try. |
| **persona** | How the user wants AI to talk to them, saved with a name, a voice and tone line, and instructions. |
| **Persona Builder** and **Context Builder** | Chats where an AI helps the user draft a persona or context items. |
| **personal info** | The user's full name, postal address, phone number and email address. |
| **progress score** and **confidence label** | A number for how far along a goal is, shown with a label that says how sure PersonaSync is about it. |
| **reader** | An AI tool (through a delivery or a copy from the Use with AI page), a connected tool or the Builders' AI provider, when it gets the user's context. |
| **session** | One connection from a connected tool, from when it connects until it disconnects. |
| **sharing log** | A record of each read by a connected tool, plus every delivery and copy to an AI tool. |
| **signing in** | Entering a password to use what PersonaSync keeps online, such as the hosted copy or syncing between devices. The local app opens without signing in. |
| **step limit** | The most steps a Builder can take to answer one message. It is a setting, so a test can read the number. |
| **the system** | PersonaSync as a whole, used when a requirement does not depend on which part does the work. |
| **Use with AI page** | The web app page where the user picks a saved persona, adds their context if they want it and copies the text to paste into an AI tool. |
| **web app** | The PersonaSync pages the user opens in a web browser. |

# Change Management Plan

The Change Management Plan covers how people start using PersonaSync: [who the plan is for](#who-this-plan-is-for), [how people learn the product](#training), [how the product fits with their current tools](#working-with-users-existing-tools), [how problems get fixed](#how-issues-get-resolved) and [how the new build rolls out](#rolling-out-the-new-build).

## Who This Plan Is For

**What is change management?** Change management is helping people adopt a new system and use it well, and it often happens in three steps, known as [Lewin's model](https://www.bmc.com/blogs/lewin-three-stage-model-change/): unfreeze, transition and refreeze. Unfreeze happens during analysis and design. Transition is the technical install plus getting people on board. Refreeze makes the new way the norm, through FAQs, help desks and office hours. The course textbook (listed under References) also names three roles: the change sponsor, the change agents and the targets, the people the change affects.

**For PersonaSync:** unfreeze is the analysis and design in this document. Transition is installing PersonaSync and setting up a persona and context. Refreeze is the help that keeps people using it, until they reach for PersonaSync whenever they open a new AI chat.

The PersonaSync team is the change sponsor and the change agent. In a solo project, both roles fall to me. The targets are two groups: everyday individuals, and freelancers, contractors and solo owners. This plan focuses on individuals first, with freelancers, contractors and solo owners as the business side. PersonaSync holds personal context, so it is not designed out of the box for company teams. A team version may come later, but it is outside this project's current scope. The table below shows each group and the team.

| Group | Role | Why they might hold back | What is in it for them |
| --- | --- | --- | --- |
| Everyday individuals | Targets | Setup time, and trusting a tool with personal context | AI that works with them on their level |
| Freelancers, contractors and solo owners | Targets | The same, plus keeping client work separate | One context across their AI tools, kept apart from their clients |
| The PersonaSync team | Sponsor and change agent | Limited time as a solo team | A product built from these requirements, not just a prototype |

### Readiness and Approach

Before a change goes in, it helps to know how ready people are for it. Some people are ready to switch, some are interested but hesitant, and some push back. Both groups of targets likely include all three kinds of users, and the plan meets each one differently:

- **Ready users** tend to be on board already. They may feel the cost of re-explaining themselves to their favorite AI tools, so the quick start is designed to get them up and running fast.
- **Reluctant users** may like the idea but not the setup time. Persona templates and the Builders help cut that time, because the Builders draft from a conversation.
- **Resistant users** may not want a tool holding personal context. The design keeps their data wherever they choose, and nothing an AI suggests is saved until they approve it.

There are several ways to get people to change. PersonaSync uses the **rational-empirical strategy**, which means showing each person what is in it for them. Other strategies, such as rewards and penalties, usually need an organization behind them. Here, each person chooses for themselves.

### What Is Built So Far

The [online demo](https://app.personasync.dev) works today. It is an earlier version of PersonaSync, with sample data. Most of this plan describes the new build, the version designed from these requirements, which is not built yet. The table below shows where each part of the plan stands, using the status labels from [Reading the Requirements](#reading-the-requirements).

| What the plan relies on | Status |
| --- | --- |
| The How It Works page, persona templates, the Persona Builder and Context Builder, sample goals, the Trash for goals, the shared-demo notice and the idle-start notice | works in demo |
| The local app, which keeps the user's data wherever they choose | designed, not built |
| The quick start and the Use with AI page | designed, not built |
| Export, loading an export back in and deleting everything | designed, not built |
| The browser extension | designed, not built (extension) |
| Syncing through the hosted copy, personal info syncing, the Claude connection and delivery formats | designed, not built |
| The report form, help page tutorials, info boxes and a starter persona from a personality test | planned |

## Training

The textbook says training should help people do their tasks, with the use cases as the outline. It names three ways to train: one-on-one, classroom and computer-based. A common failure point is training piled on top of normal work, with no time set aside for it.

### Training for Everyday Individuals

**For PersonaSync:** PersonaSync's use cases give three tasks: write a persona, build context and use both in an AI tool. Everyday individuals set up PersonaSync at home with no trainer or class, so I chose computer-based training that is self-paced and sits inside the product. People learn while they use it, which may cut down the time they need to set aside for training.

Training starts with the [online demo](https://app.personasync.dev), a working early version of PersonaSync with sample data. The [How It Works](https://app.personasync.dev/how-it-works) page explains persona and context. Persona templates give a starting point, and [My Context](https://app.personasync.dev/my-context) starts with sample goals, so a new user sees what a full context looks like. The Persona Builder and Context Builder draft from a conversation, and nothing they suggest is saved until the user approves it.

Every page says the demo is shared and asks the user not to enter real details. Practice can happen on sample data first.

In the new build, the local app would come with its own install steps. After the install, a short quick start is designed to walk a new user through the three tasks. It would offer two paths, trying a sample or setting up their own, and the user could skip it. Later, a user could also bring in the result of a personality test they took elsewhere, and PersonaSync would draft a starter persona from it for them to confirm. Whichever path they take, they make a persona, then use their persona and context in an AI tool for the first time.

More help is planned for the new build. Short tutorials on a help page would show each task step by step. Small info boxes beside each feature would explain it right where the user needs it.

### Training for Freelancers, Contractors and Solo Owners

Freelancers, contractors and solo owners follow the same path, with the same planned tutorials and info boxes. Their extra step is keeping client work separate. A freelancer can make a persona for each kind of work, such as one for writing and one for design, and keep client names and details out of their personal context. Self-paced training suits this group too, since they work independently and may adopt PersonaSync when they are ready.

## Working With Users' Existing Tools

PersonaSync is a helper tool that works alongside the tools users already have. The idea is "train your AI once, use it everywhere." Users keep the AI tools they like, and PersonaSync is designed to bring the same persona and context to each one. That makes it easier to move between AI tools and get the most out of each tool's free or paid plan.

### Adapting for Everyday Individuals

Everyday individuals already use a computer, a browser, files and AI tools, and many use those tools' memory and custom-instruction features. PersonaSync is designed to work alongside those features, and users can keep using them.

PersonaSync is designed to reach users in several ways. The online demo works today, and the rest are designed, not built yet.

- **Online demo:** it runs in a browser with nothing to install.
- **Local app:** keeps personas and context on the user's computer, an external drive or a network folder, and personal info on the computer itself, with no sign-in required. It is designed for macOS 14 or later.
- **Syncing between devices:** a user can turn on a hosted copy, locked with a key only they hold. If two devices change the same item, the latest change is kept and the other waits under "Needs attention." Personal info has its own switch and stays out of the hosted copy.
- **Use with AI:** turns a persona, plus context if the user wants it, into text to paste into their AI tool. It is the fallback when nothing else fits.
- **Browser extension:** finds Claude, ChatGPT, Gemini or Grok in the open tab and puts the text in the message box, starting with Claude. It never presses send. If that fails, it copies the text for the user to paste.
- **Claude connection:** Claude can read the user's context through the Model Context Protocol, an open standard for connecting tools to AI.
- **Delivery formats:** each AI tool gets its own format, shaped the way that tool reads best and trimmed to fit. Shorter text may use fewer tokens and lower costs.

The goal is for delivery formats to update themselves as AI tools change. If a new format causes trouble, the user can go back to the previous one. Each tool's website is handled separately, so a fix for one does not affect the others. Claude comes first, and ChatGPT, Gemini and Grok are planned.

Users can also leave with their data. The design gives them an export file they can load back in, and a way to delete everything. Personal info is designed to stay out of an export unless the file is locked with a password.

### Adapting for Freelancers, Contractors and Solo Owners

Freelancers, contractors and solo owners have the same options as everyday individuals. What changes is keeping client work apart from personal context. If a client asks them to use a certain AI tool, they can bring the same persona to it.

Their context belongs to them. The design gives no client, employer, HR team or admin a way to see it, and there is no team dashboard. When a job ends, the freelancer could export a backup, then delete anything they added for that job.

Solo owners can mix work and personal context if they so choose. The business is theirs, so business context makes sense, and better context tends to give better answers. If a solo owner hires someone later, the new hire sets up PersonaSync for themselves.

## How Issues Get Resolved

Resolving issues follows three steps: self-help, reporting and fixing. The textbook calls the first two support. Online help comes first, and harder problems go to a person. Fixing is part of maintenance, covered under [Maintaining PersonaSync](#maintaining-personasync).

### Resolving Issues for Everyday Individuals

**Self-help:** the first stop is the product itself. The [How It Works](https://app.personasync.dev/how-it-works) page answers common questions, and plain notices explain common snags, such as the online demo taking up to a minute to start after it sits idle. A deleted goal waits in the [Trash](https://app.personasync.dev/trash) for 30 days and can be restored. The How It Works page, the notices and the Trash work in the demo today. In the new build, the local app is designed to tell the user what happened when something goes wrong, such as a folder it cannot reach.

**Reporting:** when self-help is not enough, the user can report the problem to the PersonaSync team through a report form, planned for the new build. A report should leave out personal details.

**Fixing:** reports would be sorted by the fix order under [Maintaining PersonaSync](#maintaining-personasync). Each fix is reviewed, and a bad fix can be rolled back. A report would stay open until its fix is checked, and the fix would go out with a short note on what changed. There is no set reply time yet.

### Resolving Issues for Freelancers, Contractors and Solo Owners

Freelancers, contractors and solo owners follow the same three steps. Their reports should also leave out client names and client work. Their fixes go in the same order as everyone else's, described under [Maintaining PersonaSync](#maintaining-personasync).

## The PersonaSync Team's Side of the Change

In this solo project, the PersonaSync team is me. The team's work has three parts: rolling out the new build, maintaining it and checking that the change worked. The section ends with ideas for after the new build.

### Rolling Out the New Build

There are [four common ways to roll out a new system](https://eng.libretexts.org/Courses/Delta_College/CS11_-_Informations_Systems/02%3A_Information_Systems_for_Strategic_Advantage/2.04%3A_Information_Systems_Development/2.4L%3A_Project_Implementation). Direct conversion switches everyone at once, with no fallback. Parallel runs the old and new systems side by side, which costs more but is safer. Phased rolls out one part at a time, and pilot starts with one group. Cloud teams use [newer names](https://thenewstack.io/deployment-strategies/) for two of these. Blue-green is a kind of parallel, and canary is a kind of pilot.

**For PersonaSync:** the move from the online demo, which I still update, to the new build would use a **blue-green rollout**. The new build would go up beside the demo, which stays up and running. The site would switch over once the new build passes its automatic checks and a usability test. Both are still to be set up. I chose blue-green for little or no downtime and a fast rollback, at the cost of running two copies for a while. The demo is at an early stage, so the switch carries little risk and needs no notice. Canary, which tests on a small group of real users first, fits better once more people use PersonaSync.

If the new build is not far enough along by the end of the course, the online demo stays up as the working version. The local app and browser extension can roll out later, one at a time, once they are built.

### Maintaining PersonaSync

Maintenance keeps a system working after launch. The textbook treats it as turning each report into a change request, then deciding which requests come first. Many teams run this work as the DevOps loop: plan, code, build, test, release, deploy, operate and monitor, then back to plan.

**For PersonaSync:** change requests are sorted in this order:

1. Safety and privacy
2. Anything that loses data
3. Anything that blocks a task
4. Wording and looks

I keep each fix small and review it. The new build is designed to run automatic checks on every change, and a fix goes in after the checks pass. Fixes to the website would reach users through the same blue-green switch, so a bad fix can be rolled back the same way. Each release follows the DevOps loop.

### Checking That the Change Worked

The check has three parts. The textbook names two kinds of project assessment. A system review asks whether the system delivered what it promised, and a project team review records lessons learned. [Lewin's model](https://www.bmc.com/blogs/lewin-three-stage-model-change/) names the third part, refreeze: making the new way stick.

**System review:** a usability test with five tasks and a written standard for passing each one. The tasks were drafted for an earlier design and are to be updated for the new build. The test has not been run yet. Once people use the new build, their reports would add to the system review.

**Project team review:** the online demo, built as a quick prototype, taught me to design the systems before building them. This time I did that, from these requirements and diagrams. Working from the systems means I can own the language, so I can own the code, so I can own the product.

**Refreeze:** the new habit may stick once opening PersonaSync before a new AI chat takes less effort than re-explaining. Each round of test results and reports goes into the next update of this plan.

### Ideas After the New Build

Five ideas could follow:

- **Showing changes:** the Context Builder would show what changed in a saved item, the way refining a persona does in the demo.
- **More control over context:** users would choose more precisely which AI tools receive their context.
- **Backup reminders:** the app could remind users to export a backup.
- **Plain-text export:** an export could include plain-text copies of the persona and context that other tools can read.
- **Sign-in options:** the local app could offer a way to sign in for people who want one.

# Traceability Links

I linked each use case, class and activity diagram to the requirements it shows. Every diagram links to at least one requirement. A requirement that no diagram shows yet is marked TBD, in the table after the three diagram tables. The last table goes the other way: one row per requirement, naming the part of each diagram that shows it. The diagrams themselves are linked under Software Artifacts.

## Use Case Diagram Traceability

| Artifact ID | Artifact Name | Requirement ID |
| --- | --- | --- |
| use-case-diagram-1-web-app.png | Use Case Diagram 1: Your persona and context in the web app | FR1-8, FR10-14, FR16, FR18, FR25, FR30, FR43-47, FR52-53, FR55, FR59, FR62, FR69, NFR44 |
| use-case-diagram-2-browser-extension.png | Use Case Diagram 2: Your persona and context where you work | FR32, FR34-38, FR49, NFR45-46 |

## Class Diagram Traceability

| Artifact Name | Requirement ID |
| --- | --- |
| Package diagram | FR18, FR21-22, FR24, FR30, FR34, FR36-38, FR43-47, FR49-52, FR59, FR62, NFR3-4, NFR14, NFR21, NFR37, NFR44 |
| Persona package class diagram | FR1-8, FR19, FR25, FR35, FR54, FR56, FR58, NFR21 |
| Context package class diagram | FR9-17, FR19, FR25-29, FR44, FR48, FR53-58, FR64, FR66-68, NFR14-16, NFR39, NFR44 |
| Storage package class diagram | FR55, FR59-63, FR65, FR67, NFR4-5, NFR15, NFR17-20, NFR35-38 |
| CommonParts package class diagram | FR49-54, NFR40-41 |

## Activity Diagram Traceability

| Artifact ID | Artifact Name | Requirement ID |
| --- | --- | --- |
| activity-diagram-1-deliver-to-an-ai-tool.png | Activity Diagram 1: Deliver your persona and context to an AI tool | FR29, FR32, FR34-39, FR49, NFR11-12 |
| activity-diagram-2-review-a-suggestion.png | Activity Diagram 2: Review a suggested change before it's saved | FR4, FR13, FR16, FR18, FR21-22, FR24-25, FR27-28 |

## Requirements with No Diagram

No diagram shows these requirements yet, so they are marked TBD. Most are qualities, like speed, accessibility and where PersonaSync runs, that a use case, class or activity diagram does not draw.

| Requirement ID | Diagram |
| --- | --- |
| FR20, FR23, FR31, FR33, FR40-42, FR70 | TBD |
| NFR1-2, NFR6-10, NFR13, NFR22-34, NFR42-43, NFR47 | TBD |

## Requirement by Requirement

| Requirement ID | Use case diagram | Class diagram | Activity diagram |
| --- | --- | --- | --- |
| FR1 | Use Case Diagram 1: Write or edit a persona | Persona package class diagram: PersonaBase (personaName, voiceAndTone, aiInstructions); PersonaCollection.createPersona() | TBD |
| FR2 | Use Case Diagram 1: Write or edit a persona | Persona package class diagram: PersonaCollection.createPersona(); CameFrom.writtenByYou | TBD |
| FR3 | Use Case Diagram 1: Start from a template | Persona package class diagram: PersonaTemplate (makes a DraftPersona); PersonaCollection.saveKeptDraft() | TBD |
| FR4 | Use Case Diagram 1: Write or edit a persona (with the Builders' AI provider actor) | Persona package class diagram: PersonaBuilder.propose_persona() (makes a DraftPersona) | Activity Diagram 2: Suggest a change (a persona edit); Take it in as a draft (nothing is saved yet) |
| FR5 | Use Case Diagram 1: Write or edit a persona | Persona package class diagram: PersonaCollection.updatePersona() | TBD |
| FR6 | Use Case Diagram 1: Write or edit a persona | Persona package class diagram: PersonaDifferences.findPersonaDifferences() | TBD |
| FR7 | Use Case Diagram 1: Set a default persona | Persona package class diagram: PersonaCollection.setDefaultPersona(); PersonaCollection.defaultPersonaId | TBD |
| FR8 | Use Case Diagram 1: Set a default persona | Persona package class diagram: PersonaCollection.clearDefaultPersona() | TBD |
| FR9 | TBD | Context package class diagram: ContextCollection (holds goals, milestones, backgroundFacts, contextNotes) | TBD |
| FR10 | Use Case Diagram 1: Add or edit a goal and log a check-in | Context package class diagram: ContextCollection.createGoal(), createMilestone(), createBackgroundFact(), createContextNote(); CameFrom.writtenByYou | TBD |
| FR11 | Use Case Diagram 1: Add or edit a goal and log a check-in | Context package class diagram: ContextCollection.updateGoal() | TBD |
| FR12 | Use Case Diagram 1: Edit background facts, milestones and notes | Context package class diagram: ContextCollection.updateBackgroundFact(), updateMilestone(), updateContextNote() | TBD |
| FR13 | Use Case Diagram 1: Add or edit a goal and log a check-in | Context package class diagram: ContextBuilder.propose_goal_check_in(); DraftGoalCheckIn | Activity Diagram 2: Show the card where you're working; Was it a check-in?; Update the goal's progress score |
| FR14 | Use Case Diagram 1: See a goal's progress score and confidence label | Context package class diagram: GoalScore (score, confidenceLabel); GoalScorePhrase (phraseText, confidenceLabel) | TBD |
| FR15 | TBD | Context package class diagram: ContextCollection first-run and demo note (loadSampleContext(), SAMPLE_CONTEXT); ContextBase.isSample | TBD |
| FR16 | Use Case Diagram 1: Build your context with the Context Builder | Context package class diagram: ContextBuilder (propose_goal(), propose_background_fact(), propose_context_note()); ContextDraft | Activity Diagram 2: Suggest a change (a goal, a note); Show the card where you're working |
| FR17 | TBD | Context package class diagram: ContextBuilder.propose_milestone(); DraftMilestone | TBD |
| FR18 | Use Case Diagram 1: Review a suggestion: keep, edit or dismiss | Package diagram: DraftReview (keep, edit or dismiss any AI suggestion) | Activity Diagram 2: Hold it in the waiting list; Keep, edit or dismiss? |
| FR19 | TBD | Persona package class diagram: DraftPersona.sentByTool<br>Context package class diagram: ContextDraft.sentByTool | TBD |
| FR20 | TBD | TBD | TBD |
| FR21 | TBD | Package diagram: DraftReview (flags any that need a closer look) | Activity Diagram 2: Flag it if it needs a closer look |
| FR22 | TBD | Package diagram: DraftReview (flags any that need a closer look) | Activity Diagram 2: Flag it if it needs a closer look |
| FR23 | TBD | TBD | TBD |
| FR24 | TBD | Package diagram: DraftReview (flags any that need a closer look) | Activity Diagram 2: Flag it if it needs a closer look |
| FR25 | Use Case Diagram 1: Review a suggestion: keep, edit or dismiss | Persona package class diagram: PersonaCollection.saveKeptDraft()<br>Context package class diagram: ContextCollection.saveKeptDraft(); ContextDraft (note: kept only through saveKeptDraft) | Activity Diagram 2: Take it in as a draft (nothing is saved yet); Save it (only on the keep or edit path); The rule (note) |
| FR26 | TBD | Context package class diagram: DraftGoal.refinesGoalId | TBD |
| FR27 | TBD | Context package class diagram: ContextBase.isAiGenerated | Activity Diagram 2: Add the AI-drafted mark |
| FR28 | TBD | Context package class diagram: ContextBase.isAiGenerated | Activity Diagram 2: Add the AI-drafted mark (after the keep and edit paths join) |
| FR29 | TBD | Context package class diagram: ContextDraft (note: kept only through saveKeptDraft) | Activity Diagram 1: Load the persona and kept context items only; The rule (note) |
| FR30 | Use Case Diagram 1: Copy a persona and context from the Use with AI page | Package diagram: WebApp uses Adapter | TBD |
| FR31 | TBD | TBD | TBD |
| FR32 | Use Case Diagram 2: Detect which AI tool is open | TBD | Activity Diagram 1: Detect which AI tool is open |
| FR33 | TBD | TBD | TBD |
| FR34 | Use Case Diagram 2: Choose a persona, or None | Package diagram: BrowserExtension (persona picker) | Activity Diagram 1: Show the persona picker; Choose a persona, or None |
| FR35 | Use Case Diagram 2: List your default persona first in the picker | Persona package class diagram: PersonaCollection.defaultPersonaId | Activity Diagram 1: Has a default persona?; List the default persona first in the picker |
| FR36 | Use Case Diagram 2: Shape and trim it for that AI tool | Package diagram: Adapter (shapes and trims your persona and context for each AI tool) | Activity Diagram 1: Shape and trim it for this AI tool |
| FR37 | Use Case Diagram 2: Shape and trim it for that AI tool | Package diagram: Adapter (trims) | Activity Diagram 1: Shape and trim it for this AI tool |
| FR38 | Use Case Diagram 2: Deliver your persona and context to the AI tool's message box | Package diagram: BrowserExtension (puts your persona and context into the AI tool's message box); «flow» delivers (BrowserExtension to AI tool) | Activity Diagram 1: Insert the text in the AI tool's message box |
| FR39 | TBD | TBD | Activity Diagram 1: Show the text, unsent; Read it over and press send |
| FR40 | TBD | TBD | TBD |
| FR41 | TBD | TBD | TBD |
| FR42 | TBD | TBD | TBD |
| FR43 | Use Case Diagram 1: Read your context (never change it), with the Connected tool actor | Package diagram: «flow» connected tool reads (MCP), from Sharing to the AI tool | TBD |
| FR44 | Use Case Diagram 1: Read your context (never change it) | Context package class diagram: ContextReader (read and list actions only)<br>Package diagram: «flow» write door (AI tool to Integrations, which drops items into DraftReview) | TBD |
| FR45 | Use Case Diagram 1: Choose what each connected tool can see, or stop it | Package diagram: Sharing | TBD |
| FR46 | Use Case Diagram 1: Choose what each connected tool can see, or stop it | Package diagram: Sharing | TBD |
| FR47 | Use Case Diagram 1: Choose what each connected tool can see, or stop it | Package diagram: Sharing | TBD |
| FR48 | TBD | Context package class diagram: ContextCollection.hideFromAi(), showToAi(); ContextBase.isHiddenFromAi, fieldsHiddenFromAi; ContextReader (reads, leaving out what you hid) | TBD |
| FR49 | Use Case Diagram 2: Record the delivery in the sharing log | Package diagram: records delivery (BrowserExtension to Sharing)<br>CommonParts package class diagram: SharingLogEntry (what went out, where it went, when, kind: delivered); BrowserExtension records delivery | Activity Diagram 1: Record the delivery in the sharing log |
| FR50 | TBD | Package diagram: Sharing (tool reads, deliveries, copies)<br>CommonParts package class diagram: SharingLogEntry (kind: copied) | TBD |
| FR51 | TBD | Package diagram: Sharing (tool reads, deliveries, copies)<br>CommonParts package class diagram: SharingLogEntry (kind: read) | TBD |
| FR52 | Use Case Diagram 1: View the sharing log | Package diagram: WebApp uses Sharing<br>CommonParts package class diagram: Sharing shows SharingLogEntry | TBD |
| FR53 | Use Case Diagram 1: Move a goal to the Trash and restore it | Context package class diagram: ContextCollection.deleteGoal(); ContextStore.moveToTrash()<br>CommonParts package class diagram: TrashEntry (days left out of 30) | TBD |
| FR54 | TBD | Persona package class diagram: PersonaCollection.deletePersona()<br>Context package class diagram: ContextCollection.deleteMilestone(), deleteBackgroundFact(), deleteContextNote()<br>CommonParts package class diagram: DeletionRecord (one record for everything deleted) | TBD |
| FR55 | Use Case Diagram 1: Move a goal to the Trash and restore it | Context package class diagram: ContextCollection.restoreGoal()<br>Storage package class diagram: The Trash rule (note: restoring starts from an id) | TBD |
| FR56 | TBD | Persona package class diagram: PersonaCollection.restorePersona()<br>Context package class diagram: ContextCollection.restoreMilestone(), restoreBackgroundFact(), restoreContextNote() | TBD |
| FR57 | TBD | Context package class diagram: ContextStore.deleteForever() | TBD |
| FR58 | TBD | Persona package class diagram: PersonaStore.deleteForever()<br>Context package class diagram: ContextStore.deleteForever() | TBD |
| FR59 | Use Case Diagram 1: Export or delete everything | Package diagram: Storage (exported)<br>Storage package class diagram: ExportFile (everything you keep, in one file) | TBD |
| FR60 | TBD | Storage package class diagram: ExportFile (note: run on a schedule to a drive or folder you pick) | TBD |
| FR61 | TBD | Storage package class diagram: ExportLoader (loads an export file back in) | TBD |
| FR62 | Use Case Diagram 1: Sign in and sync between devices | Package diagram: Sync (keeps your devices and the hosted copy in step)<br>Storage package class diagram: Hosted copy note (personas and context, both together, one switch); Sync note (the one hosted copy on switch) | TBD |
| FR63 | TBD | Storage package class diagram: Sync note (Turn off hosted copy removes it after one are you sure?) | TBD |
| FR64 | TBD | Context package class diagram: PersonalInfo (fullName, postalAddress, phoneNumber, emailAddress); PersonalInfo.updatePersonalInfo() | TBD |
| FR65 | TBD | Storage package class diagram: DevicePersonalInfoStore (note: syncs only if you turn on its own switch); Sync note (personal info's own switch) | TBD |
| FR66 | TBD | Context package class diagram: PersonalInfo.sharePersonalInfoOnce() (note: in one delivery, after you pick it) | TBD |
| FR67 | TBD | Context package class diagram: PersonalInfo.clearPersonalInfo(); PersonalInfoStore.clear()<br>Storage package class diagram: DevicePersonalInfoStore (note: clear() after one are you sure?, no Trash) | TBD |
| FR68 | TBD | Context package class diagram: ContextCollection first-run and demo note (clearSampleContext()); ContextBase.isSample | TBD |
| FR69 | Use Case Diagram 1: Export or delete everything | TBD | TBD |
| FR70 | TBD | TBD | TBD |
| NFR1 | TBD | TBD | TBD |
| NFR2 | TBD | TBD | TBD |
| NFR3 | TBD | Package diagram: SignIn (only for syncing and anything kept online) | TBD |
| NFR4 | TBD | Package diagram: Storage (in the local app first)<br>Storage package class diagram: Where the files sit (note: the computer, an external drive or a network folder) | TBD |
| NFR5 | TBD | Storage package class diagram: Hosted copy note (AI tools can't reach your context while your computer is off) | TBD |
| NFR6 | TBD | TBD | TBD |
| NFR7 | TBD | TBD | TBD |
| NFR8 | TBD | TBD | TBD |
| NFR9 | TBD | TBD | TBD |
| NFR10 | TBD | TBD | TBD |
| NFR11 | TBD | TBD | Activity Diagram 1: from "Open an AI tool in the browser" to "Detect which AI tool is open" |
| NFR12 | TBD | TBD | Activity Diagram 1: from "Choose a persona, or None" to "Insert the text in the AI tool's message box" |
| NFR13 | TBD | TBD | TBD |
| NFR14 | TBD | Package diagram: Sharing; reads through the privacy filter (BrowserExtension to Context)<br>Context package class diagram: ContextReader (the one door every reader goes through) | TBD |
| NFR15 | TBD | Context package class diagram: ContextReader (reads, leaving out what you put in the Trash)<br>Storage package class diagram: The Trash rule (note) | TBD |
| NFR16 | TBD | Context package class diagram: PersonalInfo (note: never in a ContextReader read); PersonalInfo.sharePersonalInfoOnce() | TBD |
| NFR17 | TBD | Storage package class diagram: ExportFile (note: personal info goes in only when you lock the file with your own password) | TBD |
| NFR18 | TBD | Storage package class diagram: Hosted copy note (no hosted personal info store) | TBD |
| NFR19 | TBD | Storage package class diagram: Hosted copy note (locked with a key only you hold) | TBD |
| NFR20 | TBD | Storage package class diagram: DevicePersonalInfoStore (note: it syncs only on its own switch, locked so the place it is hosted can't read it) | TBD |
| NFR21 | TBD | Package diagram: Builders' AI provider (the persona being refined, for the Persona Builder)<br>Persona package class diagram: Builders' AI provider (note: it never gets your context or other personas) | TBD |
| NFR22 | TBD | TBD | TBD |
| NFR23 | TBD | TBD | TBD |
| NFR24 | TBD | TBD | TBD |
| NFR25 | TBD | TBD | TBD |
| NFR26 | TBD | TBD | TBD |
| NFR27 | TBD | TBD | TBD |
| NFR28 | TBD | TBD | TBD |
| NFR29 | TBD | TBD | TBD |
| NFR30 | TBD | TBD | TBD |
| NFR31 | TBD | TBD | TBD |
| NFR32 | TBD | TBD | TBD |
| NFR33 | TBD | TBD | TBD |
| NFR34 | TBD | TBD | TBD |
| NFR35 | TBD | Storage package class diagram: If the chosen place is missing (note: not read, written or deleted until it's back) | TBD |
| NFR36 | TBD | Storage package class diagram: If the chosen place is missing (note: PersonaSync says so and waits) | TBD |
| NFR37 | TBD | Package diagram: Sync (keeps your devices and the hosted copy in step)<br>Storage package class diagram: When sync is on (note: the latest change wins, the other is kept under Needs attention, and personal info gets conflict copies too) | TBD |
| NFR38 | TBD | Storage package class diagram: DevicePersonaStore.deleteOldTrash(), DeviceContextStore.deleteOldTrash() (note: runs when the store opens) | TBD |
| NFR39 | TBD | Context package class diagram: ContextCollection.restoreGoal(); ContextNote.aboutGoalId; Milestone.comesAfterId | TBD |
| NFR40 | TBD | CommonParts package class diagram: ChatLoop.STEP_LIMIT_NOTICE; Named later note (the step limit's number) | TBD |
| NFR41 | TBD | CommonParts package class diagram: ChatLoop.STEP_LIMIT_NOTICE | TBD |
| NFR42 | TBD | TBD | TBD |
| NFR43 | TBD | TBD | TBD |
| NFR44 | Use Case Diagram 1: Read your context (never change it), with the Connected tool actor (such as Claude, through MCP) | Package diagram: «flow» connected tool reads (MCP)<br>Context package class diagram: ContextReader (note: the six read tools, as the AI sees them) | TBD |
| NFR45 | Use Case Diagram 2: the AI tool actor (Claude), on Deliver your persona and context to the AI tool's message box | TBD | TBD |
| NFR46 | Use Case Diagram 2: the AI tool actor (ChatGPT, Gemini and Grok planned) | TBD | TBD |
| NFR47 | TBD | TBD | TBD |

# Software Artifacts

This section links every artifact I made for the midterm and since, plus the earlier in-class work they build on. I presented the midterm on October 28, 2026.

Most links open files in this repository. The links under [In the product repository](#in-the-product-repository) open PersonaSync's repository, which is private. Those files hold the working design of the product, so they stay out of this public repository.

## PersonaSync

- [Online demo](https://app.personasync.dev): a shared copy of the web app, with sample data, that anyone can try
- [Project website](https://artiebowman.github.io/GVSU-CIS641-PersonaSync/)
- [Repository README](../README.md)

## Requirements

- [Final requirements document](software_requirements_specification_final.md), this document
- [Change Management Plan](#change-management-plan), in this document
- [Traceability Links](#traceability-links), in this document
- [Midterm requirements document](software_requirements_specification.md), kept as it was at the midterm
- [Project proposal](proposal.md)

## Diagrams made since the midterm

The traceability tables in this document link each of these diagrams to its requirements. They replace the use case, class and activity diagrams from in-class activities 2 and 3.

Use case diagrams

- [Use Case Diagram 1: Your persona and context in the web app](../artifacts/use-case-diagram-1-web-app.png)
- [Use Case Diagram 2: Your persona and context where you work](../artifacts/use-case-diagram-2-browser-extension.png)

Class diagrams

- [Package diagram](../artifacts/package-diagram.png)
- [Persona package class diagram](../artifacts/class-diagram-persona.png)
- [Context package class diagram](../artifacts/class-diagram-context.png)
- [Storage package class diagram](../artifacts/class-diagram-storage.png)
- [CommonParts package class diagram](../artifacts/class-diagram-commonparts.png)

Activity diagrams

- [Activity Diagram 1: Deliver your persona and context to an AI tool](../artifacts/activity-diagram-1-deliver-to-an-ai-tool.png)
- [Activity Diagram 2: Review a suggested change before it's saved](../artifacts/activity-diagram-2-review-a-suggestion.png)

Design document

- [Persona Package: Class and Object Diagrams (PDF)](../artifacts/persona-package-class-and-object-diagrams.pdf): every class in the Persona package, with an object diagram for each (December 2026)

## Presentations

- [Final presentation slides](Bowman_PersonaSync_final_slides.pdf) (presented December 9, 2026)
- [Midterm presentation slides](Bowman_PersonaSync_slides.pdf) (presented October 28, 2026)

## Earlier in-class work

I made these for in-class activities before the midterm.

- [In-class activity 4: sequence and state machine diagrams](../artifacts/ica4-sequence-and-state-machine-diagrams.pdf) (October 11, 2026)
  - [Sequence diagram (image)](../artifacts/ica4-sequence-diagram-deliver-context.png)
  - [State machine diagram (image)](../artifacts/ica4-state-machine-contextblock.png)
  - [Scripts that draw the two diagrams](../artifacts/source/ica4/)
- [In-class activity 3: CRC cards and class diagram](../artifacts/ica3-crc-cards-and-class-diagram.pdf) (October 2026)
- [In-class activity 2: use case and activity diagrams](../artifacts/ica2-use-case-and-activity-diagrams.pdf) (September 2026)
- [In-class activity 1: system request](../artifacts/ica1-system-request.pdf) (September 22, 2026)

## In the product repository

These links open PersonaSync's private repository, which is shared with Dr. Sutrave. They need access to that repository; anyone else sees a "not found" page. The three diagrams here are the working versions that the public copies above come from, each with a plain-language guide that walks through it.

- [Names and definitions](https://github.com/artiebowman/personasync/blob/main/docs/names-and-definitions.md): every package, class, field and action, and what each one means, in plain words (the working record is the [names chart](https://github.com/artiebowman/personasync/blob/main/docs/names.md))
- [Package diagram, working version](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/package-diagram.png) and [its guide](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/package-diagram-guide.md)
- [Persona package class diagram, working version](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/persona-class-diagram.png) and [its guide](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/persona-class-diagram-guide.md)
- [Context package class diagram, working version](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/context-class-diagram.png) and [its guide](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/context-class-diagram-guide.md)
- [PersonaSync architecture overview (PDF)](https://github.com/artiebowman/personasync/blob/main/docs/architecture/personasync-architecture.pdf): the package diagram and the Persona and Context packages in one document
- [Persona package sheet (PDF)](https://github.com/artiebowman/personasync/blob/main/docs/architecture/persona-package-sheet.pdf)
- [Context package sheet (PDF)](https://github.com/artiebowman/personasync/blob/main/docs/architecture/context-package-sheet.pdf)
- [Storage package class diagram guide](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/storage-class-diagram-guide.md) and [CommonParts package class diagram guide](https://github.com/artiebowman/personasync/blob/main/docs/diagrams/commonparts-class-diagram-guide.md): plain-language walk-throughs of the other two class diagrams
- [Persona package pseudocode](https://github.com/artiebowman/personasync/blob/main/docs/pseudocode/persona.md): walked through line by line with the design; not yet approved for the build
- [Context package pseudocode](https://github.com/artiebowman/personasync/blob/main/docs/pseudocode/context.md): work in progress, a first full draft
- [Decision log](https://github.com/artiebowman/personasync/blob/main/docs/decision-log.md): the design decisions behind PersonaSync, numbered in the order they were made

# References

- ISO/IEC/IEEE 29148:2018, the international requirements standard. The requirement wording follows it.
- Alan Dennis, Barbara Haley Wixom and David Tegarden, *Systems Analysis and Design: An Object-Oriented Approach with UML*, 6th edition (Wiley), the course textbook. The operational, performance and security types come from it, and so do the Change Management Plan's roles, readiness types, training methods, support, maintenance and project assessment.
- BMC, [Lewin's three-stage model of change](https://www.bmc.com/blogs/lewin-three-stage-model-change/). The Change Management Plan's unfreeze, transition and refreeze steps follow it.
- David T. Bourgeois, [Project Implementation](https://eng.libretexts.org/Courses/Delta_College/CS11_-_Informations_Systems/02%3A_Information_Systems_for_Strategic_Advantage/2.04%3A_Information_Systems_Development/2.4L%3A_Project_Implementation), an open textbook chapter. The four rollout methods follow it.
- The New Stack, [Six Strategies for Application Deployment](https://thenewstack.io/deployment-strategies/). The blue-green and canary terms follow it.
- ISO/IEC 25010:2011, the international quality standard for software. The usability, reliability and compatibility types come from it.
- Google, [Largest Contentful Paint](https://web.dev/articles/lcp). A page counts as loading well when its main content shows within 2.5 seconds; NFR9 follows it.
- Nielsen Norman Group, [response times](https://www.nngroup.com/articles/response-times-3-important-limits/). 10 seconds is about the limit for keeping a user's attention; NFR10 follows it.
- W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/). NFR27 and NFR28 follow it.
