## Status(force: integer)
CoqIDE typically sets `force` to `false`. 
```html
<call val="Status"><bool val="${force}"/></call>
```
### Returns
*  
```html
<status>
  <string>${path}</string>
  <string>${proofName}</string>
  <string>${allProofs}</string>
  <string>${proofNumber}</string>
</status>
```
