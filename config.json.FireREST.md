[[Home]] | [[FireREST-CV]] > [[Configure FireREST]]

### FireREST Configuration

### Reference

#### <img height=16px src=wrench.png> `FireREST`
Maps to JSON object that defines general service configuration.
Example: <pre>"FireREST":{
  "title":"Raspberry Pi FireFUSE",
  "provider":"FireFUSE",
  "version":{"major":1,"minor":2,"patch":3}
}
</pre>

#### <img height=16px src=wrench.png> `title`
Maps to JSON string with a descriptive title for the _FireREST&trade;_ service.
Example: <pre>"title":"Raspberry Pi FireFUSE"</pre>

#### <img height=16px src=wrench.png> `provider`
Maps to JSON string that identifies the content provider for the service. 
Supported content providers are:

* `Demo` static demonstration content
* `FireFUSE` live camera content provided by FireFUSE.

Example: <pre>"provider":"Demo"</pre>

#### <img height=16px src=wrench.png> `version`
Maps to JSON object that identifies the version of the service. 
Example: <pre>"version":{"major":1,"minor":2,"patch":3}</pre>

### See Also
* [[Configure FireREST]]
* [[config.json]]
* [[config.json.cv]]
* [[config.json.FireREST]]
