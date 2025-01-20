
Its the start of the academic year and we thought we would kick it off with writing a roadmap for VsCoq.

*Note that the features / issues highlighted in this document are those we guarantee we will tackle in the coming year. It is not an exhaustive list.*

## Goals

VsCoq aims to make programming in Coq easy, efficient and rock solid by:
- helping core users to optimize their workflows
- helping teachers build better learning tools for their students
- helping students to get started in the world of Coq

## Last year

The main focus of the year 2023/2024 was to bring VsCoq to a "stable" state and with a VsCoq Legacy feature parity. We estimate this task is around 70-80% complete. The biggest blocking bugs have been resolved, most of the features of VsCoq Legacy are back and we even have a host of new features. This puts us in a place where we can start thinking about what's next in terms of features.

## Themes

We categorize the improvements to VsCoq that we wish to focus on in the following broad themes.

### Editor features

This includes anything pertaining to the editor functions of our extension. Things such as:
- automatic formatting
  - of formulas (e.g. statements)
  - of tactics (e.g. indentation/bulleting, linearization of compound ltac expressions)
- better syntax coloration
  - given by the language server, not by an approximated grammar on the editor side
- code actions (e.g symbol renaming)
- inspection
  - jump to definition
  - docstrings

But also improving the build system to have a watch feature, etc...

### Goal View

The goal view is in a stable enough state that we can start thinking of interactive actions from the goal view.
- Hover on goal view terms to inspect them
- Click on actions (operate a tactic on a sub term, etc..)
- Optimization -> We can always aim at making Pretty printing faster
- Fancy notations (mathjax)

### Queries

VsCoq introduces the concept of a query panel. This is suited to a more traditional ```Search``` function in which a search is global. Coq does not work this way and a Query is typically tied to a file and execution state.

In the coming year we plan to improve upon both of these ideas:
- A more local query system tied to the goal view and only searches in the context of the displayed goal(s)
- A more global approach which searches the entire project (not only in the `Require` files, also inide docstrings, ...)

### Onboarding

The subject of onboarding is extremely pertinent to VsCoq. This covers two broad areas:
- A one click install experience, dependant on the coq platform
- A better access to documentation and tutorials
- Ability to run in the browser (e.g. vscode.dev)

### Opaque modifications

These are used to qualify changes that will impact the user but not in a direct way (code re-architecture, optimisations)

## Next year for VsCoq

| Mark  | Description             |
| ----- | ----------------------- |
| :star:    | Priority                |
| :rooster:    | Requires changes in Coq |
| :running:    | Stretch goal            |
| [ ]   | WIP                     |
| [x]   | DONE                    |

- [ ] Fixing most of the remaining bugs :star:

### Editor features
- [ ] Having a formatter ([248](https://github.com/coq-community/vscoq/issues/248), [247](https://github.com/coq-community/vscoq/issues/247)) :star:
- [ ] Handling syntaxic coloring in the server ([578](https://github.com/coq-community/vscoq/issues/578))
- [ ] Preliminary build watch feature: notify when a dependency has changed and offer him to reload ([768](https://github.com/coq-community/vscoq/issues/768)) :star:
- [ ] Proper watch system with dynamic registration of errors in workspace (follows from above) :rooster: 
- [ ] Compile before require ([252](https://github.com/coq-community/vscoq/issues/252))
- [ ] Proof of concept for doc strings on hover([990](https://github.com/coq-community/vscoq/issues/990)):star: 
- [ ] Proper doc string system :rooster: 
- [ ] Better outline / Folding ranges ([799](https://github.com/coq-community/vscoq/issues/799), [137](https://github.com/coq-community/vscoq/issues/137)) :star:
- [X] Jump to definition ([214](https://github.com/coq-community/vscoq/issues/214)) :star:
- [ ] Coq interruption ([373](https://github.com/coq-community/vscoq/issues/373)) :star:
- [ ] Better visualisation for continuous mode ([743](https://github.com/coq-community/vscoq/issues/743))
- [ ] Add timing information to decorations ([231](https://github.com/coq-community/vscoq/issues/231))
- [ ] Auto-completion ([571](https://github.com/coq-community/vscoq/issues/571), [792](https://github.com/coq-community/vscoq/issues/792)) :running:
- [ ] Support for multi-root workspace ([683](https://github.com/coq-community/vscoq/issues/683))
- [X] Better _CoqProject parsing ([316](https://github.com/coq-community/vscoq/issues/316)) :star:


### Goal view / Queries

#### An interactive goal view
- [ ] Proof of concept for hover in the goal view: the user should get an ```About``` on the term he is hovering on (([992](https://github.com/coq-community/vscoq/issues/992)) :star:
- [ ] Query shortcuts from symbols in the goal view ([283](https://github.com/coq-community/vscoq/issues/283))
- [ ] Make the query panel a part of the goal view :star:
*This will allow a number of improvements: make it clear in what state you are performing a query, easy access to results and space gain, lay the groundwork for more interactivity (apply a theorem on click)*
Issues linked to improving queries that will likely be solved by this: ([659](https://github.com/coq-community/vscoq/issues/659), [759](https://github.com/coq-community/vscoq/issues/759), [906](https://github.com/coq-community/vscoq/issues/906), [607](https://github.com/coq-community/vscoq/issues/607))
- [ ] More info for queries with no results ([153](https://github.com/coq-community/vscoq/issues/153))

#### A better an more efficient goal view
- [ ] Having seperate scrollable spaces for goals and hypotheses ([133](https://github.com/coq-community/vscoq/issues/133))
- [ ] Fold goals with an ellipsis depending on window size ([872](https://github.com/coq-community/vscoq/issues/872)) :runner: 

### Onboarding
- [ ] Easy access to the documentation: a command that triggers a search in the documentation and displays it in a new buffer (([993](https://github.com/coq-community/vscoq/issues/993)) :star:
- [ ] User manual for vscoq (([991](https://github.com/coq-community/vscoq/issues/991)) :star:
- [ ] Bundle vscoq in the coq-platform ([472](https://github.com/coq-community/vscoq/issues/472)) :star:
- [ ] Get a one click install (after installing the extension) (([994](https://github.com/coq-community/vscoq/issues/994)) (Dependant on the previous goal) :star:


### Opaque changes
- [ ] Rearchitecture the language server [465](https://github.com/coq-community/vscoq/issues/465) :running: 
- [ ] Build an optimizer ([503](https://github.com/coq-community/vscoq/issues/503)) :running: 


## Work in coq

While working on the language server and this road map, it has come to my attention that changes in Coq would make it extermely more efficient/easy to build a language server.

### Doc strings / documentation
First of all, working on a concept of doc string and how it integrates with Coq.
Working on documentation in of itself. This is partially addressed by several projects (such as coq platform docs ?).

### Queries
Working on a "global" query system seems to be a very important topic as well. This would complement the context dependant system that is currently in place and should also work hand in hand with a better documentation system.

### A word on Interp / Synterp phase

```mermaid
flowchart LR;
  subgraph synterp
    A[Raw Text] --parsing--> B[Expr];
  end
  subgraph interp
    B1[Expr] --globalisation--> C[Glob]
    C --type checking--> D[Constr]
  end
  subgraph pp
    D1[Contr] --pretty printing--> E[Pp]
    E --pp-display lib--> F[DOM]
  end
  synterp --> interp;
  interp --> pp;
```

The previous diagram represents the full life cycle of a term in Coq from the raw text to the display in, say the VsCoq goal view.

Currently in vscoq we rely on the separation of parsing in execution which of course stops right after obtaining an AST (i.e. the Expr datatype, just before the globalisation stage).

Once we execute a sentence, we end up recording the information after type checking, i.e. Constr, in which we also loose a lot of information that was part of the transient Glob data (location for example). Oversimplifying a bit ("nat",loc) as Expr becomes ("Coq.Init.Logic.nat",loc) as Glob and finally "Coq.Init.Logic.nat" as Contr. The former data lacks the precise meaning of "nat", the latter its location in the input text.


```mermaid
flowchart LR;
    B1("(nat,loc)") --globalisation--> C("(Coq.Init.Datatypes.nat,loc)")
    C --type checking--> D("Coq.Init.Datatypes.nat")
```


It is my argument that we should push for separating the globalisation from the interp (type checking phase. This would allow to record a lot of meta-data which will allow us to do many elegant things with no hacks, e.g. hovering for info (even types), jump-to-def, renaming of a symbol... all this without executing the document.

With current Coq semantics this cannot be done in a sound way, but maybe could be approximated with the results updated to the sound info after executing.
(example problem:
~~~coq
Definition X := hard to type term.

Module M. Inductive foo : Prop := Foo. End M.
Module N. Inductive foo : Prop := Foo (_:X). End M.
Import M. Import N.

Check foo_rect.
(* N.foo_rect if X : Prop or SProp, otherwise M.foo_rect *)
~~~
in general any command which generates definitions based on a term cannot be predicted without execution)