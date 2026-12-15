# FactCheckSheetRef


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**name** | **str** |  | 
**period** | **str** |  | [optional] 
**status** | **str** |  | 

## Example

```python
from llmpulse.models.fact_check_sheet_ref import FactCheckSheetRef

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSheetRef from a JSON string
fact_check_sheet_ref_instance = FactCheckSheetRef.from_json(json)
# print the JSON string representation of the object
print(FactCheckSheetRef.to_json())

# convert the object into a dict
fact_check_sheet_ref_dict = fact_check_sheet_ref_instance.to_dict()
# create an instance of FactCheckSheetRef from a dict
fact_check_sheet_ref_from_dict = FactCheckSheetRef.from_dict(fact_check_sheet_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


