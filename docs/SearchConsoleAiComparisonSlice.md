# SearchConsoleAiComparisonSlice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**overall_impressions** | **int** |  | [optional] 
**overall_clicks** | **int** |  | [optional] 
**overall_ctr** | **float** |  | [optional] 
**position** | **float** |  | [optional] 
**ai_impressions** | **int** |  | [optional] 
**ai_clicks** | **int** |  | [optional] 
**ai_ctr** | **float** |  | [optional] 
**classic_impressions** | **int** |  | [optional] 
**classic_clicks** | **int** |  | [optional] 
**classic_ctr** | **float** |  | [optional] 
**ai_impressions_pct** | **float** |  | [optional] 
**ai_clicks_pct** | **float** |  | [optional] 
**ctr_diff_pp** | **float** | Generative AI CTR minus Classic CTR in percentage points | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_slice import SearchConsoleAiComparisonSlice

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonSlice from a JSON string
search_console_ai_comparison_slice_instance = SearchConsoleAiComparisonSlice.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonSlice.to_json())

# convert the object into a dict
search_console_ai_comparison_slice_dict = search_console_ai_comparison_slice_instance.to_dict()
# create an instance of SearchConsoleAiComparisonSlice from a dict
search_console_ai_comparison_slice_from_dict = SearchConsoleAiComparisonSlice.from_dict(search_console_ai_comparison_slice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


