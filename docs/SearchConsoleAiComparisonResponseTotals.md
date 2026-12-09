# SearchConsoleAiComparisonResponseTotals


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**overall** | [**SearchConsoleMetrics**](SearchConsoleMetrics.md) |  | [optional] 
**generative_ai** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] 
**classic** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] 
**ai_share** | [**SearchConsoleAiShare**](SearchConsoleAiShare.md) |  | [optional] 
**ctr_diff_pp** | **float** |  | [optional] 
**ctr_ratio** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_response_totals import SearchConsoleAiComparisonResponseTotals

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonResponseTotals from a JSON string
search_console_ai_comparison_response_totals_instance = SearchConsoleAiComparisonResponseTotals.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonResponseTotals.to_json())

# convert the object into a dict
search_console_ai_comparison_response_totals_dict = search_console_ai_comparison_response_totals_instance.to_dict()
# create an instance of SearchConsoleAiComparisonResponseTotals from a dict
search_console_ai_comparison_response_totals_from_dict = SearchConsoleAiComparisonResponseTotals.from_dict(search_console_ai_comparison_response_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


