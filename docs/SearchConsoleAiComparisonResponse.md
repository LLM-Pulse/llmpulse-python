# SearchConsoleAiComparisonResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_property** | [**SearchConsoleProperty**](SearchConsoleProperty.md) |  | [optional] 
**properties** | [**List[SearchConsoleProperty]**](SearchConsoleProperty.md) |  | [optional] 
**excluded_properties** | [**List[SearchConsoleExcludedProperty]**](SearchConsoleExcludedProperty.md) |  | [optional] 
**property_errors** | [**List[SearchConsolePropertyError]**](SearchConsolePropertyError.md) |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**data_through** | **date** |  | [optional] 
**search_type** | **str** |  | [optional] 
**generative_ai_available_since** | **date** |  | [optional] 
**window_predates_generative_ai** | **bool** |  | [optional] 
**totals** | [**SearchConsoleAiComparisonResponseTotals**](SearchConsoleAiComparisonResponseTotals.md) |  | [optional] 
**previous** | [**SearchConsoleAiComparisonResponsePrevious**](SearchConsoleAiComparisonResponsePrevious.md) |  | [optional] 
**by_device** | [**List[SearchConsoleAiComparisonSlice]**](SearchConsoleAiComparisonSlice.md) |  | [optional] 
**by_country** | [**List[SearchConsoleAiComparisonSlice]**](SearchConsoleAiComparisonSlice.md) |  | [optional] 
**sections** | [**List[SearchConsoleAiComparisonSection]**](SearchConsoleAiComparisonSection.md) |  | [optional] 
**page_coverage** | [**SearchConsoleAiComparisonResponsePageCoverage**](SearchConsoleAiComparisonResponsePageCoverage.md) |  | [optional] 
**view** | **str** |  | [optional] 
**sort** | **str** |  | [optional] 
**direction** | **str** |  | [optional] 
**page** | **int** |  | [optional] 
**per_page** | **int** |  | [optional] 
**total** | **int** |  | [optional] 
**truncated** | **bool** |  | [optional] 
**data** | [**List[SearchConsoleAiComparisonPageRow]**](SearchConsoleAiComparisonPageRow.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_response import SearchConsoleAiComparisonResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonResponse from a JSON string
search_console_ai_comparison_response_instance = SearchConsoleAiComparisonResponse.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonResponse.to_json())

# convert the object into a dict
search_console_ai_comparison_response_dict = search_console_ai_comparison_response_instance.to_dict()
# create an instance of SearchConsoleAiComparisonResponse from a dict
search_console_ai_comparison_response_from_dict = SearchConsoleAiComparisonResponse.from_dict(search_console_ai_comparison_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


