Communicates an unstructured (i.e. plaintext) message. `level` is one of `{info,warning,notice,error,debug}`. For example: in response to an [[Add|Command: Add]](`_,"Axiom foo: nat.",true`) with `verbose=true`, message `foo is assumed` will be emitted.
```xml
<feedback object="state" route="0">
  <state_id val="${stateId}"/>
  <feedback_content val="message">
    <message>
      <message_level val="${level}"/>
      <string>${message}</string>
    </message>
  </feedback_content>
</feedback>
```
