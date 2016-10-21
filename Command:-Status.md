## Status(force: integer)
CoqIDE typically sets `force` to `false`. 
```html
<call val="Status"><bool val="${force}"/></call>
```
### Returns
* [Documentation of return value](https://github.com/coq/coq/blob/trunk/ide/interface.mli#L32)
```html
<status>
  <list><string>${pathPart1}</string>...<string>${pathPartN}</string></list>
  <string>${proofName}</string>
  <list><string>${pendingProof1}</string>...<string>${pendingProofN}</string></list>
  <int>${proofNumber}</int>
</status>
```
