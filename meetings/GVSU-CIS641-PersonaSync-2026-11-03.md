Team name: PersonaSync

Members present: Artie Bowman

Date: 2026-11-03

Time: Working sessions, 9:00 AM – 3:00 PM and evening

Discussion points:

* Minutes check: entries are complete through Week 9; the Week 9 entry was filed today. The midterm slides PDF in the repository was replaced with the corrected version.
* Naming pass, package level: the names of all fourteen packages were finalized after several rounds of structured review from different roles (product, design and architecture, development, testing, security, operations), plus fresh readers who had not seen the project and a check of UML and textbook vocabulary. Four packages were renamed for clarity. Each package now has a one-line definition and a status (built, partly built, planned, designed, or later).
* Naming pass, first package: every class, field and action in the persona package was named and defined, including where each lives and who receives each piece of information. A draft class diagram was used to find gaps before review.
* Naming patterns recorded so the remaining packages follow the same rules, for example: names shared across packages stay general, names used by one package carry that package's word, and screen wording comes first.
* The review found one bug: in one edge case an edit can be lost while the screen reports success. It is logged for a fix.
* Diagrams: the system package diagram and the first package's class diagram were reviewed by the same six roles plus a UML and textbook check. Fixes: the layers now follow the textbook's order, the notation follows standard UML, and the one place user data goes to an outside service is now drawn. Each diagram has a plain-language guide beside it, and one script builds the printable architecture documents from the diagrams and guides.
* Second review of the redrawn package diagram: every earlier fix was confirmed, and the reviewers found a few remaining issues: two missing dependency lines, one step of the walk-through with no line on the drawing, the two diagrams telling the outside-service step differently, and wording that described a designed security check as if it were built. Those fixes are being applied now and go back to the review for one more loop before they are committed. A cleanup to reduce crossing lines was logged for a later pass.
* Naming pass, second package: the context package (goals, check-ins, background notes and progress scoring) went through the same process: a draft built from the code, a class diagram drawn to find gaps, three rounds of the six-role review, and a walk-through where every class, field and action was confirmed one at a time. The review also logged 18 bugs with their exact places in the code, a shipping plan and a set of tests. Several of the bugs are privacy gaps where a hidden item could still reach an outside AI tool. They get fixed before any screen lets you hide items. The write-up and the final class diagram come next.

Goals for next week (include responsibilities)

* Naming pass for the remaining packages, starting with the context package (Artie).
* Class diagrams from the confirmed names (Artie).
* Start the Companion build toward the 11/20 freeze (Artie).
