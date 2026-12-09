# SearchConsoleAiComparisonPageRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**section** | **str** |  | [optional] 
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
**ctr_diff_pp** | **float** |  | [optional] 
**ai_impressions_previous** | **int** |  | [optional] 
**ai_clicks_previous** | **int** |  | [optional] 
**ai_impressions_change** | **int** |  | [optional] 
**ai_clicks_change** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_page_row import SearchConsoleAiComparisonPageRow

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonPageRow from a JSON string
search_console_ai_comparison_page_row_instance = SearchConsoleAiComparisonPageRow.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonPageRow.to_json())

# convert the object into a dict
search_console_ai_comparison_page_row_dict = search_console_ai_comparison_page_row_instance.to_dict()
# create an instance of SearchConsoleAiComparisonPageRow from a dict
search_console_ai_comparison_page_row_from_dict = SearchConsoleAiComparisonPageRow.from_dict(search_console_ai_comparison_page_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


