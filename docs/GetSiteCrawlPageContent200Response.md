# GetSiteCrawlPageContent200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**found** | **bool** |  | [optional] 
**format** | **str** |  | [optional] 
**compare_run_id** | **int** |  | [optional] 
**content** | **str** |  | [optional] 
**diff** | **object** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_site_crawl_page_content200_response import GetSiteCrawlPageContent200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSiteCrawlPageContent200Response from a JSON string
get_site_crawl_page_content200_response_instance = GetSiteCrawlPageContent200Response.from_json(json)
# print the JSON string representation of the object
print(GetSiteCrawlPageContent200Response.to_json())

# convert the object into a dict
get_site_crawl_page_content200_response_dict = get_site_crawl_page_content200_response_instance.to_dict()
# create an instance of GetSiteCrawlPageContent200Response from a dict
get_site_crawl_page_content200_response_from_dict = GetSiteCrawlPageContent200Response.from_dict(get_site_crawl_page_content200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


