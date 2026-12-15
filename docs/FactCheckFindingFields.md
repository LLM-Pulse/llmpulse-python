# FactCheckFindingFields


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**title** | **str** |  | 
**truth** | **str** |  | [optional] 
**topic** | **str** |  | 
**severity** | **str** |  | 
**status** | **str** |  | 

## Example

```python
from llmpulse.models.fact_check_finding_fields import FactCheckFindingFields

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingFields from a JSON string
fact_check_finding_fields_instance = FactCheckFindingFields.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingFields.to_json())

# convert the object into a dict
fact_check_finding_fields_dict = fact_check_finding_fields_instance.to_dict()
# create an instance of FactCheckFindingFields from a dict
fact_check_finding_fields_from_dict = FactCheckFindingFields.from_dict(fact_check_finding_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


