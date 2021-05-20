## OptiBP Widget

This widget will launch the OptiBP app to read systolic and diastolic BP readings and then populate the results in the specified fields.

### Field attributes

| Field Attribute        | Usage                                      | Required                               |
| ----------------------|:-------------------------------------------|:---------------------------------------|
| key                  | Unique of the field                          |             yes                        |
| type                  | Type of the field                          |             yes                        |
| label			| OptiBP widget label		| yes					|
| optibp_button_bg_color| Background color of the OptiBP launch button | no |
| optibp_button_text_color | Text color of the OptiBP launch button | no |
| optibp_data	| JSON Array containing clientid and clientOpenSRPId | yes |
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
To make a field required add `v_required` attribute with value `true`.  The text on the `err` attribute will be displayed to the user in case the field is not filled.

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
