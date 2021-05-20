## OptiBP Widget

This widget will launch the OptiBP app to read systolic and diastolic BP readings and then populate the results in the specified fields.

### Field attributes

| Field Attribute        | Usage                                      | Required                               |
| ----------------------|:-------------------------------------------|:---------------------------------------|
| key                  | Unique of the field                          |             yes                        |
| type                  | Type of the field                          |             yes                        |
| label			| OptiBP widget label		| yes					|
| optibp_button_bg_color| Background color of the OptiBP launch button | no |
| optibp_button_text_color | Text-color of the OptiBP launch button | no |
| optibp_data	| JSON object containing clientid and clientOpenSRPId | yes |
| fields_to_use_value	| Contains the keys of fields on which BP reading will be populated | yes |
| relevance	| Holds the rules to show/hide the specific field.  This can use rules engine/ the line relevance | no |
| calculations     | Holds the link to the rules files that has a calculation that affects the field in question | no  |
| openmrs_entity_parent | Holds the concept id of the parent concept in OpenMRS | yes |
| openmrs_entity | Holds the entity type on OpenMRS e.g `Person`, `Address`, `Concept` | yes	|
| openmrs_entity_id | Holds the concept id from OpenMRS	| no	|

### Example JSON

```json
    {
        "key": "record_bp_using_optibp_button",
        "openmrs_entity_parent": "",
        "openmrs_entity": "concept",
        "openmrs_entity_id": "",
        "type": "optibp",
        "label": "Measure woman blood pressure using OptiBP",
        "optibp_button_bg_color": "#d32f2f",
        "optibp_button_text_color": "#FFFFFF",
        "read_only": false,
        "optibp_data": {
          "clientId": "",
          "clientOpenSRPId": ""
        },
        "fields_to_use_value": [
          "bp_systolic",
          "bp_diastolic"
        ],
        "relevance": {
          "rules-engine": {
            "ex-rules": {
              "rules-file": "physical-exam-relevance-rules.yml"
            }
          }
        }
      }

```

### Required Status
`optibp_data` --- This field should be populated programmatically before starting the form. It should contain the `clientId` and `clientOpenSRPId` JSON Object. `FormUtils.createOptiBPDataObject(clientId, clientOpenSRPId)` utils method can be used which will return the required object.

`fields_to_use_value` --- This field should contain a JSON Array of keys of the fields on which BP readings will be populated. The index 0 should have the key of systolic BP reading field and index 1 should have the diastolic BP reading field key.

### Rules
#### Calculations
```
  "calculation": {
    "rules-engine": {
      "ex-rules": {
        "rules-file": "sample-calculation-rules.yml"
      }
    }
  }
```
The block above shows the rules engine relevance block.

#### Relevance
```
"relevance": {
    "rules-engine": {
      "ex-rules": {
        "rules-file": "sample-relevance-rules.yml"
      }
    }
  }
```
The block above shows the rules engine relevance block. 
