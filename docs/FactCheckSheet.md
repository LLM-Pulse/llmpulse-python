# FactCheckSheet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Pass it as fact_sheet_id to the other Fact Check endpoints | 
**name** | **str** |  | 
**period** | **str** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] 
**status** | **str** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results | 
**checks_from** | **date** | It checks answers from this day | 
**checks_until** | **date** | The last day it checks answers, or null to check until another fact sheet replaces it | [optional] 
**collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] 
**facts** | **int** | Accepted facts it checks answers against | 
**answers_checked** | **int** | Answers it checked to date | 
**errors** | **int** | Its confirmed errors | 
**created_at** | **datetime** |  | [optional] 
**app_url** | **str** | The fact sheet&#39;s results in the app | [optional] 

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


