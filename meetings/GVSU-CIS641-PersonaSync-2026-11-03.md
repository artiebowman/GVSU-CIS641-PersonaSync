Team name: PersonaSync

Members present: Artie Bowman

Date: 2026-11-03

Time: Working sessions, 9:00 AM – 3:00 PM and evening; 11/4, 9:15 AM – 12:00 PM and evening

Discussion points:

* Minutes check: entries are complete through Week 9; the Week 9 entry was filed today. The midterm slides PDF in the repository was replaced with the corrected version.
* Naming pass, package level: the names of all fourteen packages were finalized after several rounds of structured review from different roles (product, design and architecture, development, testing, security, operations), plus fresh review passes from outside angles and a check of UML and textbook vocabulary. Four packages were renamed for clarity. Each package now has a one-line definition and a status (built, partly built, planned, designed, or later).
* Naming pass, first package: every class, field and action in the persona package was named and defined, including where each lives and who receives each piece of information. A draft class diagram was used to find gaps before review.
* Naming patterns recorded so the remaining packages follow the same rules, for example: names shared across packages stay general, names used by one package carry that package's word, and screen wording comes first.
* The review found one bug: in one edge case an edit can be lost while the screen reports success. It is logged for a fix.
* Diagrams: the system package diagram and the first package's class diagram were reviewed by the same six roles plus a UML and textbook check. Fixes: the layers now follow the textbook's order, the notation follows standard UML, and the one place user data goes to an outside service is now drawn. Each diagram has a plain-language guide beside it, and one script builds the printable architecture documents from the diagrams and guides.
* Second review of the redrawn package diagram: every earlier fix was confirmed, and the reviewers found a few remaining issues: two missing dependency lines, one step of the walk-through with no line on the drawing, the two diagrams telling the outside-service step differently, and wording that described a designed security check as if it were built. Those fixes are being applied now and go back to the review for one more loop before they are committed. A cleanup to reduce crossing lines was logged for a later pass.
* Naming pass, second package: the context package (goals, check-ins, background notes and progress scoring) went through the same process: a draft built from the code, a class diagram drawn to find gaps, three rounds of the six-role review, and a walk-through where every class, field and action was confirmed one at a time. The review also logged 18 bugs with their exact places in the code, a shipping plan and a set of tests. Several fixes are planned before any screen lets you hide items. The write-up and the final class diagram come next.
* Second package write-up and diagram (11/3, night): the final names, definitions and class diagram were written up, with a plain-language guide. Eight reviewers checked the diagram and the guide against the final name tables, and the easy fixes were applied.
* Plan review (11/3, night): six roles reviewed the plan from here to the 11/20 freeze. They agreed the order works for the design work, but a full rebuild doesn't fit by 11/20. What gets built for the freeze is decided after the diagrams are done and before any code starts.
* Review before publishing (11/4): the night's work got a full review pass before it was published. It found one blocker (a note on one diagram put a check in the wrong place), about forty small fixes and six judgment calls. All were applied, a recheck came back clear, and the work was published.
* Diagram fix: where two lines cross, the crossing now reads as a clean jump in a light grey, matching the system diagram.
* A one-page vision was written so every working session starts from the same plan: the system is rebuilt from the diagrams, the existing code is a reference, the live site stays up as a working demo while the new build is made, and every package gets the same set of deliverables. Every judgment call is made by the owner; reviews only propose.
* Working rules updated: only real deadlines are fixed dates, and everything else is an ordered list of steps. The summer records were retired in favor of the current decision log and backlog.
* Repo cleanup and the move to the new build were reviewed in two rounds: tag the current version, build the new one alongside it, then switch over once, with a way back. The calls from those rounds are being worked through one at a time, and each set goes back to review before anything changes.
* Spending limits and an alert were set on the AI service account.
* A read-only audit of the existing code was completed, covering its safety settings, where data goes, its tests and its features. Its findings feed the cleanup and the requirements spec.
* Hosted demo (11/4, evening): the demo stays up. Safety limits and a framework upgrade were reviewed by four roles and are now in a pull request for review before they go live. A website pass comes next: the How It Works page, the "coming soon" cards and the site's wording, checked against the current plan.

Goals for next week (include responsibilities)

* Finish the open review calls and the repo cleanup (Artie).
* Write one package's pseudocode by hand as the example, then name the shared-parts package (Artie).
* Decide what gets built for the 11/20 freeze, before any code starts (Artie).
* Minutes for Week 11 by Tuesday 11/10 (Artie).

Edited 2026-11-08: reworded one line about the context package's planned fixes in this public record; the plan itself is unchanged.
