# SearchConsoleBingComparisonResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The page URL or the query as Google writes it (as Bing does on a row only Bing lists) | [optional] 
**presence** | **str** |  | [optional] 
**clicks** | **int** | Google and Bing clicks summed | [optional] 
**google_clicks** | **int** |  | [optional] 
**google_impressions** | **int** |  | [optional] 
**google_position** | **float** | Google average position (lower is better) | [optional] 
**bing_clicks** | **int** |  | [optional] 
**bing_impressions** | **int** |  | [optional] 
**bing_position** | **float** | Bing average position when shown, weighted by impressions (lower is better) | [optional] 
**bing_share** | **float** | Bing&#39;s part (0..1) of the row&#39;s clicks. Null when Bing does not list it or it has no clicks. | [optional] 
**leader** | **str** | The engine ranking the row at least one position higher; null when both rank within one position or one engine does not list it | [optional] 

## Example

```python
from llmpulse.models.search_console_bing_comparison_response_data_inner import SearchConsoleBingComparisonResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleBingComparisonResponseDataInner from a JSON string
search_console_bing_comparison_response_data_inner_instance = SearchConsoleBingComparisonResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleBingComparisonResponseDataInner.to_json())

# convert the object into a dict
search_console_bing_comparison_response_data_inner_dict = search_console_bing_comparison_response_data_inner_instance.to_dict()
# create an instance of SearchConsoleBingComparisonResponseDataInner from a dict
search_console_bing_comparison_response_data_inner_from_dict = SearchConsoleBingComparisonResponseDataInner.from_dict(search_console_bing_comparison_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


