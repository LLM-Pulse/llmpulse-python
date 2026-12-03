# FactCheckFindingsResponseFilters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fact_sheet_id** | **int** |  | [optional] 
**status** | **str** |  | [optional] 
**model** | **str** |  | [optional] 
**fixed** | **bool** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_findings_response_filters import FactCheckFindingsResponseFilters

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingsResponseFilters from a JSON string
fact_check_findings_response_filters_instance = FactCheckFindingsResponseFilters.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingsResponseFilters.to_json())

# convert the object into a dict
fact_check_findings_response_filters_dict = fact_check_findings_response_filters_instance.to_dict()
# create an instance of FactCheckFindingsResponseFilters from a dict
fact_check_findings_response_filters_from_dict = FactCheckFindingsResponseFilters.from_dict(fact_check_findings_response_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


