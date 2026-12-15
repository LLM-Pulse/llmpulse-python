# FactCheckQuota

Monthly account Fact Check run quota; null for project-scoped keys

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used** | **int** |  | 
**limit** | **int** |  | [optional] 
**remaining** | **int** |  | [optional] 
**unlimited** | **bool** |  | 
**resets_on** | **date** |  | 

## Example

```python
from llmpulse.models.fact_check_quota import FactCheckQuota

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckQuota from a JSON string
fact_check_quota_instance = FactCheckQuota.from_json(json)
# print the JSON string representation of the object
print(FactCheckQuota.to_json())

# convert the object into a dict
fact_check_quota_dict = fact_check_quota_instance.to_dict()
# create an instance of FactCheckQuota from a dict
fact_check_quota_from_dict = FactCheckQuota.from_dict(fact_check_quota_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


