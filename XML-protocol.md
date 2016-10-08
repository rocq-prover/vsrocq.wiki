This documentation aims to provide a "hands on" description of the XML protocol that coqtop and coqide use to communicate.
A somewhat out-of-date description of the async state machine is [documented here](https://github.com/ejgallego/jscoq/blob/master/etc/notes/coq-notes.md). Typings for the protocol can be [found here](https://github.com/coq/coq/blob/trunk/ide/interface.mli#L222).

* **[[The state machine|STM]]**
* **Commands**
 - [[Add|Command: Add]]
 - [[EditAt|Command: EditAt]]
 - [[Init|Command: Init]]
 - [[Goal|Command: Goal]]
 - [[Status|Command: Status]]
 - [[Query|Command: Query]]
 - [[Evars|Command: Evars]]
 - [[Hints|Command: Hints]]
 - [[Search|Command: Search]]
 - [[GetOptions|Command: GetOptions]]
 - [[SetOptions|Command: SetOptions]]
 - [[MkCases|Command: MkCases]]
 - [[StopWorker|Command: StopWorker]]
 - [[PrintAst|Command: PrintAst]]
 - [[Annotate|Command: Annotate]]
* **Feedback messages**
 + [[Added Axiom|Feedback: Added Axiom]]
 + [[Processing|Feedback: Processing]]
 + [[Processed|Feedback: Processed]]
 + [[Incomplete|Feedback: Incomplete]]
 + [[Complete|Feedback: Complete]]
 + [[GlobRef|Feedback: GlobRef]]
 + [[Error|Feedback: Error]]
 + [[InProgress|Feedback: InProgress]]
 + [[WorkerStatus|Feedback: WorkerStatus]]
 + [[File Dependencies|Feedback: File Dependencies]]
 + [[File Loaded|Feedback: File Loaded]]
 + [[Message|Feedback: Message]]
 + [[Custom|Feedback: Custom]]
 + [[LtacProf|Feedback: LtacProf]]



