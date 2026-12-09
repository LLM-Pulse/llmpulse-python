# SearchConsoleAiComparisonResponsePrevious


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**overall** | [**SearchConsoleMetrics**](SearchConsoleMetrics.md) |  | [optional] 
**generative_ai** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] 
**classic** | [**SearchConsoleAiMetrics**](SearchConsoleAiMetrics.md) |  | [optional] 
**ai_share** | [**SearchConsoleAiShare**](SearchConsoleAiShare.md) |  | [optional] 
**deltas** | [**SearchConsoleAiComparisonResponsePreviousDeltas**](SearchConsoleAiComparisonResponsePreviousDeltas.md) |  | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_response_previous import SearchConsoleAiComparisonResponsePrevious

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonResponsePrevious from a JSON string
search_console_ai_comparison_response_previous_instance = SearchConsoleAiComparisonResponsePrevious.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonResponsePrevious.to_json())

# convert the object into a dict
search_console_ai_comparison_response_previous_dict = search_console_ai_comparison_response_previous_instance.to_dict()
# create an instance of SearchConsoleAiComparisonResponsePrevious from a dict
search_console_ai_comparison_response_previous_from_dict = SearchConsoleAiComparisonResponsePrevious.from_dict(search_console_ai_comparison_response_previous_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


