# GetSiteCrawlSegments200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**dimension_id** | **int** |  | [optional] 
**total** | **int** |  | 
**data** | **List[object]** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_site_crawl_segments200_response import GetSiteCrawlSegments200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSiteCrawlSegments200Response from a JSON string
get_site_crawl_segments200_response_instance = GetSiteCrawlSegments200Response.from_json(json)
# print the JSON string representation of the object
print(GetSiteCrawlSegments200Response.to_json())

# convert the object into a dict
get_site_crawl_segments200_response_dict = get_site_crawl_segments200_response_instance.to_dict()
# create an instance of GetSiteCrawlSegments200Response from a dict
get_site_crawl_segments200_response_from_dict = GetSiteCrawlSegments200Response.from_dict(get_site_crawl_segments200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


