# FactCheckSheet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**name** | **str** |  | 
**period** | **str** |  | [optional] 
**status** | **str** |  | 
**checks_from** | **date** |  | 
**checks_until** | **date** |  | [optional] 
**collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] 
**facts** | **int** |  | 
**runs** | **int** | Completed Fact Check runs using this sheet | 
**answers_checked** | **int** | Answers checked in its latest completed run | 
**errors** | **int** | Confirmed errors in its latest completed run | 
**created_at** | **datetime** |  | [optional] 
**app_url** | **str** | The fact sheet&#39;s page in the app | [optional] 

## Example

```python
from llmpulse.models.fact_check_sheet import FactCheckSheet

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSheet from a JSON string
fact_check_sheet_instance = FactCheckSheet.from_json(json)
# print the JSON string representation of the object
print(FactCheckSheet.to_json())

# convert the object into a dict
fact_check_sheet_dict = fact_check_sheet_instance.to_dict()
# create an instance of FactCheckSheet from a dict
fact_check_sheet_from_dict = FactCheckSheet.from_dict(fact_check_sheet_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


