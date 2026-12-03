# FactCheckFindingResponseAllOfFact

The fact it contradicts; null when the finding has none

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**statement** | **str** |  | 
**topic** | **str** |  | 
**status** | **str** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected | 
**period** | **str** | The period a fact sheet&#39;s figure covers; null for a fact that is simply true now and for every fact read from the website | [optional] 
**origin** | **str** | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team | 
**team** | **bool** | Set by the brand&#39;s team rather than read from the site | 
**source_url** | **str** |  | [optional] 
**observed_on** | **date** | When the site was read for it | [optional] 
**original_statement** | **str** | The site&#39;s wording, when the team reworded the fact | [optional] 
**conflict_key** | **str** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) | [optional] 

## Example

```python
from llmpulse.models.fact_check_finding_response_all_of_fact import FactCheckFindingResponseAllOfFact

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingResponseAllOfFact from a JSON string
fact_check_finding_response_all_of_fact_instance = FactCheckFindingResponseAllOfFact.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingResponseAllOfFact.to_json())

# convert the object into a dict
fact_check_finding_response_all_of_fact_dict = fact_check_finding_response_all_of_fact_instance.to_dict()
# create an instance of FactCheckFindingResponseAllOfFact from a dict
fact_check_finding_response_all_of_fact_from_dict = FactCheckFindingResponseAllOfFact.from_dict(fact_check_finding_response_all_of_fact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


