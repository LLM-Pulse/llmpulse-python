# GetSiteCrawlInlinks200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**total** | **int** |  | 
**total_inlinks_unique** | **int** |  | [optional] 
**is_capped_sample** | **bool** |  | [optional] 
**data** | **List[object]** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_site_crawl_inlinks200_response import GetSiteCrawlInlinks200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSiteCrawlInlinks200Response from a JSON string
get_site_crawl_inlinks200_response_instance = GetSiteCrawlInlinks200Response.from_json(json)
# print the JSON string representation of the object
print(GetSiteCrawlInlinks200Response.to_json())

# convert the object into a dict
get_site_crawl_inlinks200_response_dict = get_site_crawl_inlinks200_response_instance.to_dict()
# create an instance of GetSiteCrawlInlinks200Response from a dict
get_site_crawl_inlinks200_response_from_dict = GetSiteCrawlInlinks200Response.from_dict(get_site_crawl_inlinks200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


