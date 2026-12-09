# SearchConsoleAiComparisonSection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**section** | **str** |  | [optional] 
**pages_count** | **int** |  | [optional] 
**ai_pages_count** | **int** |  | [optional] 
**ai_page_coverage_pct** | **float** |  | [optional] 
**overall_impressions** | **int** |  | [optional] 
**overall_clicks** | **int** |  | [optional] 
**overall_ctr** | **float** |  | [optional] 
**ai_impressions** | **int** |  | [optional] 
**ai_clicks** | **int** |  | [optional] 
**ai_ctr** | **float** |  | [optional] 
**classic_impressions** | **int** |  | [optional] 
**classic_clicks** | **int** |  | [optional] 
**classic_ctr** | **float** |  | [optional] 
**ai_impressions_pct** | **float** |  | [optional] 
**ai_clicks_pct** | **float** |  | [optional] 
**ctr_diff_pp** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_comparison_section import SearchConsoleAiComparisonSection

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiComparisonSection from a JSON string
search_console_ai_comparison_section_instance = SearchConsoleAiComparisonSection.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiComparisonSection.to_json())

# convert the object into a dict
search_console_ai_comparison_section_dict = search_console_ai_comparison_section_instance.to_dict()
# create an instance of SearchConsoleAiComparisonSection from a dict
search_console_ai_comparison_section_from_dict = SearchConsoleAiComparisonSection.from_dict(search_console_ai_comparison_section_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


