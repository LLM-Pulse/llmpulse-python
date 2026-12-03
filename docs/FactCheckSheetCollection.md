# FactCheckSheetCollection

The collection whose prompts it checks; null once that collection was deleted

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_sheet_collection import FactCheckSheetCollection

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSheetCollection from a JSON string
fact_check_sheet_collection_instance = FactCheckSheetCollection.from_json(json)
# print the JSON string representation of the object
print(FactCheckSheetCollection.to_json())

# convert the object into a dict
fact_check_sheet_collection_dict = fact_check_sheet_collection_instance.to_dict()
# create an instance of FactCheckSheetCollection from a dict
fact_check_sheet_collection_from_dict = FactCheckSheetCollection.from_dict(fact_check_sheet_collection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


