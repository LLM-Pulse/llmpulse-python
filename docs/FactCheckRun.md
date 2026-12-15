# FactCheckRun


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**mode** | **str** |  | 
**status** | **str** |  | 
**stage** | **str** |  | 
**fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**window_from** | **date** |  | 
**window_to** | **date** |  | 
**sample_size** | **int** |  | 
**answers_total** | **int** |  | 
**answers_checked** | **int** |  | 
**answers_with_error** | **int** |  | 
**accuracy** | **float** |  | [optional] 
**confirmed_count** | **int** |  | 
**partly_true_count** | **int** |  | 
**not_error_count** | **int** |  | 
**started_at** | **datetime** |  | [optional] 
**completed_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 
**error_message** | **str** |  | [optional] 
**app_url** | **str** |  | 

## Example

```python
from llmpulse.models.fact_check_run import FactCheckRun

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckRun from a JSON string
fact_check_run_instance = FactCheckRun.from_json(json)
# print the JSON string representation of the object
print(FactCheckRun.to_json())

# convert the object into a dict
fact_check_run_dict = fact_check_run_instance.to_dict()
# create an instance of FactCheckRun from a dict
fact_check_run_from_dict = FactCheckRun.from_dict(fact_check_run_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


