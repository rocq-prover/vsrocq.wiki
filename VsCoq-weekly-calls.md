VsCoq developers meet in a weekly call on Tuesdays, at 10:00 Paris time.

## Joining

We use the RENATER rendez-vous service, which you can join using your browser: https://rendez-vous.renater.fr/vscoq-weekly

## Topics for next weekly call (Apr 25, 2023)

## Notes from weekly call for Apr 18, 2023

skipped

## Notes from weekly call for Apr 11, 2023

- The parsing / execution Coq PR has been merged

## Notes from weekly call for Apr 4, 2023

- The experiments on completion are converging
- Some VsCoq performance issues were encountered on large files that need to be fixed
- One of them is the sending of highlights. Try to see if the highlights state can be represented in a more compact way.
- The Coq patch on parsing / exec separation is converging
- We should monitor the Coq 8.18 release, to align the VsCoq ones
- Mentioned the UI meeting on April 12th. It would be nice to add a completion demo to the ones for more basic features.

## Notes from weekly call for Mar 21, 2023

- unit tests (Enrico)

## Notes from weekly call for Mar 14, 2023

skipped

## Notes from weekly call for Mar 7, 2023

Summary of activity:
- Experiment developing a tool to measure how good completion is, not easy to make Python & language server communicate
- Manual / continuous checking mode
- More queries in the panel (Locate, Print)
- Client / server version
- Detection of Coq binaries: Coq PR opened, some fixes still needed
- Integration of the parsing / execution separation in Coq almost done, some work remains for `Load`
- Starting refactoring the protocol encoding using ADTs in the language server

For ranking completions, computation of intersection of types can be refined to distinguish premises and conclusion of lemmas. Suggestion to use the `EConstr.decompose_prod_n_decls` API.

## Notes from weekly call for Feb 28, 2023

### Quick status report of the main areas of work (moving to Coq master, completion, etc).

## Notes from weekly call for Feb 21, 2023

### Walkthrough of Coq

Enrico went through [these slides](https://raw.githubusercontent.com/wiki/coq/coq/files/cs1/intro-talk.pdf) talking about the mechanisms in Coq.

## Notes from weekly call for Feb 14, 2023

### VsCoq 2 status & switching the main branch to VsCoq 2

We will move the VsCoq 2 development activity to a branch named `main` which will be the default, and the VsCoq 1 dev to a `vscoq1` branch (or with a better name if we find one :) ).

The README should more clearly mention that the plan is to ship a first production-ready version at the time Coq 8.18 is released.

### VsCoq 1 status & PRs

The VsCoq 1 PRs will be prefixed by [VsCoq1] in their title so that they can quickly be spotted by VsCoq 1 maintainers (including in notifications).

### Work on autocompletion

Small demo from ITU. Completion works, with no particular filtering or ranking yet. The whole list of objets is currently fetched from Coq. Suggestion to split off the `hover` feature (as it is being implemented in https://github.com/coq-community/vscoq/issues/343) and to prepare a first prototype of auto completion that can be integrated (as long as it is not triggered too eagerly while typing).

### How does quick-fix works?

Nobody has looked at it yet, so item postponed for next week.

### Pull Request process

We will make all the dev go through PRs and issues tracked in the roadmap (including intermediate steps of the ongoing work on autocompletion).

### Debugging of vscoqtop

`vscoqtop` debug flags should be documented.