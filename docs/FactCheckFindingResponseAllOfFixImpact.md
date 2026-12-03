# FactCheckFindingResponseAllOfFixImpact

Once marked fixed, how often answers repeated it in the 30 days before the fix and since

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**before** | [**FactCheckFixWindow**](FactCheckFixWindow.md) |  | [optional] 
**after** | [**FactCheckFixWindow**](FactCheckFixWindow.md) |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_finding_response_all_of_fix_impact import FactCheckFindingResponseAllOfFixImpact

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingResponseAllOfFixImpact from a JSON string
fact_check_finding_response_all_of_fix_impact_instance = FactCheckFindingResponseAllOfFixImpact.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingResponseAllOfFixImpact.to_json())

# convert the object into a dict
fact_check_finding_response_all_of_fix_impact_dict = fact_check_finding_response_all_of_fix_impact_instance.to_dict()
# create an instance of FactCheckFindingResponseAllOfFixImpact from a dict
fact_check_finding_response_all_of_fix_impact_from_dict = FactCheckFindingResponseAllOfFixImpact.from_dict(fact_check_finding_response_all_of_fix_impact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


