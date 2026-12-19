# SearchConsoleBingComparisonResponse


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
**data_through** | **date** | The last day Google has data for | [optional] 
**site** | **str** | The Bing Webmaster Tools site compared (e.g. https://example.com/) | [optional] 
**sync_status** | **str** | State of the Bing site&#39;s daily sync: pending, syncing, completed, failed or on_hold | [optional] 
**history_current** | **bool** | False right after the Bing site was changed and before its first sync; Bing then has no rows. | [optional] 
**dimension** | **str** |  | [optional] 
**compared_from** | **date** | First day compared on both engines, the Saturday opening the first Bing week in the window (from when the window holds no Bing week) | [optional] 
**compared_to** | **date** | Last day compared on both engines, the Friday closing the last Bing week in the window (to when the window holds no Bing week) | [optional] 
**bing_weeks** | **int** | Bing weeks whose week_ending falls in the window | [optional] 
**counts** | [**SearchConsoleBingComparisonResponseCounts**](SearchConsoleBingComparisonResponseCounts.md) |  | [optional] 
**leads** | [**SearchConsoleBingComparisonResponseLeads**](SearchConsoleBingComparisonResponseLeads.md) |  | [optional] 
**shared_bing_share** | **float** | Bing&#39;s part (0..1) of the clicks on rows both engines list. Null without clicks on them. | [optional] 
**presence** | **str** |  | [optional] 
**sort** | **str** |  | [optional] 
**direction** | **str** |  | [optional] 
**page** | **int** |  | [optional] 
**per_page** | **int** |  | [optional] 
**total** | **int** | Rows that match presence and search | [optional] 
**truncated** | **bool** | True when Google or Bing listed more than the 1,000 rows by clicks compared | [optional] 
**data** | [**List[SearchConsoleBingComparisonResponseDataInner]**](SearchConsoleBingComparisonResponseDataInner.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_bing_comparison_response import SearchConsoleBingComparisonResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleBingComparisonResponse from a JSON string
search_console_bing_comparison_response_instance = SearchConsoleBingComparisonResponse.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleBingComparisonResponse.to_json())

# convert the object into a dict
search_console_bing_comparison_response_dict = search_console_bing_comparison_response_instance.to_dict()
# create an instance of SearchConsoleBingComparisonResponse from a dict
search_console_bing_comparison_response_from_dict = SearchConsoleBingComparisonResponse.from_dict(search_console_bing_comparison_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


