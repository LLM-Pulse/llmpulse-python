# GetSiteCrawlStructure200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**section** | **str** |  | 
**summary** | **object** |  | [optional] 
**robots_diff** | **object** |  | [optional] 
**languages** | **List[object]** |  | [optional] 
**near_clusters** | **List[object]** |  | [optional] 
**sampled_items** | **List[object]** |  | [optional] 
**total** | **int** |  | 
**data** | **List[object]** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_site_crawl_structure200_response import GetSiteCrawlStructure200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSiteCrawlStructure200Response from a JSON string
get_site_crawl_structure200_response_instance = GetSiteCrawlStructure200Response.from_json(json)
# print the JSON string representation of the object
print(GetSiteCrawlStructure200Response.to_json())

# convert the object into a dict
get_site_crawl_structure200_response_dict = get_site_crawl_structure200_response_instance.to_dict()
# create an instance of GetSiteCrawlStructure200Response from a dict
get_site_crawl_structure200_response_from_dict = GetSiteCrawlStructure200Response.from_dict(get_site_crawl_structure200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


