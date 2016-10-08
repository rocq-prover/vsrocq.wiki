## Query(query: string, stateId: integer)
In practice, `stateId` is 0, but the effect is to perform the query on the currently-focused state.
```html
<call val="Query">
  <pair>
    <string>${query}</string>
    <state_id val="${stateId}"/>
  </pair>
</call>
```
### Returns
*
```html
<value val="good">
  <string>${message}</string>
</value>
```
