# SearchConsoleAiComparisonResponsePageCoverage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_pages** | **int** |  | [optional] 
**ai_pages** | **int** |  | [optional] 
**ai_page_coverage_pct** | **float** |  | [optional] 
**gaps_count** | **int** |  | [optional] 
**zero_click_count** | **int** |  | [optional] 
**winners_count** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_response_page_coverage import SearchConsoleAiComparisonResponsePageCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonResponsePageCoverage from a JSON string
search_console_ai_comparison_response_page_coverage_instance = SearchConsoleAiComparisonResponsePageCoverage.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonResponsePageCoverage.to_json())

# convert the object into a dict
search_console_ai_comparison_response_page_coverage_dict = search_console_ai_comparison_response_page_coverage_instance.to_dict()
# create an instance of SearchConsoleAiComparisonResponsePageCoverage from a dict
search_console_ai_comparison_response_page_coverage_from_dict = SearchConsoleAiComparisonResponsePageCoverage.from_dict(search_console_ai_comparison_response_page_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


