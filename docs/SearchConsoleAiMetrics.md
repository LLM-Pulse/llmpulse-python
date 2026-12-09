# SearchConsoleAiMetrics


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impressions** | **int** |  | [optional] 
**clicks** | **int** |  | [optional] 
**ctr** | **float** | 0..1 fraction | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_metrics import SearchConsoleAiMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiMetrics from a JSON string
search_console_ai_metrics_instance = SearchConsoleAiMetrics.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiMetrics.to_json())

# convert the object into a dict
search_console_ai_metrics_dict = search_console_ai_metrics_instance.to_dict()
# create an instance of SearchConsoleAiMetrics from a dict
search_console_ai_metrics_from_dict = SearchConsoleAiMetrics.from_dict(search_console_ai_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


