# SearchConsoleBingComparisonResponseCounts

Rows per presence among those the search keeps

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**all** | **int** |  | [optional] 
**both** | **int** |  | [optional] 
**google_only** | **int** |  | [optional] 
**bing_only** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_bing_comparison_response_counts import SearchConsoleBingComparisonResponseCounts

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleBingComparisonResponseCounts from a JSON string
search_console_bing_comparison_response_counts_instance = SearchConsoleBingComparisonResponseCounts.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleBingComparisonResponseCounts.to_json())

# convert the object into a dict
search_console_bing_comparison_response_counts_dict = search_console_bing_comparison_response_counts_instance.to_dict()
# create an instance of SearchConsoleBingComparisonResponseCounts from a dict
search_console_bing_comparison_response_counts_from_dict = SearchConsoleBingComparisonResponseCounts.from_dict(search_console_bing_comparison_response_counts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


