# CompareSiteCrawls200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**base_run_id** | **int** |  | 
**summary** | **object** |  | [optional] 
**deltas** | **object** |  | [optional] 
**transitions** | **List[object]** |  | [optional] 
**status_transitions** | **List[object]** |  | [optional] 
**new_urls** | **List[object]** |  | [optional] 
**removed_urls** | **List[object]** |  | [optional] 
**robots_diff** | **object** |  | [optional] 
**query_ms** | **float** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.compare_site_crawls200_response import CompareSiteCrawls200Response

# TODO update the JSON string below
json = "{}"
# create an instance of CompareSiteCrawls200Response from a JSON string
compare_site_crawls200_response_instance = CompareSiteCrawls200Response.from_json(json)
# print the JSON string representation of the object
print(CompareSiteCrawls200Response.to_json())

# convert the object into a dict
compare_site_crawls200_response_dict = compare_site_crawls200_response_instance.to_dict()
# create an instance of CompareSiteCrawls200Response from a dict
compare_site_crawls200_response_from_dict = CompareSiteCrawls200Response.from_dict(compare_site_crawls200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


