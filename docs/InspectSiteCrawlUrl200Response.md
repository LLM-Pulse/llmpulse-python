# InspectSiteCrawlUrl200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**found** | **bool** |  | [optional] 
**page** | **object** |  | [optional] 
**inlinks** | **List[object]** |  | [optional] 
**custom_extracts** | **object** |  | [optional] 
**hreflangs** | **List[object]** |  | [optional] 
**logs_by_bot** | **List[object]** |  | [optional] 
**ai_citations** | **object** |  | [optional] 
**has_html_archive** | **bool** |  | [optional] 
**has_rendered_html** | **bool** |  | [optional] 
**js_parity** | **object** |  | [optional] 
**crux** | **object** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.inspect_site_crawl_url200_response import InspectSiteCrawlUrl200Response

# TODO update the JSON string below
json = "{}"
# create an instance of InspectSiteCrawlUrl200Response from a JSON string
inspect_site_crawl_url200_response_instance = InspectSiteCrawlUrl200Response.from_json(json)
# print the JSON string representation of the object
print(InspectSiteCrawlUrl200Response.to_json())

# convert the object into a dict
inspect_site_crawl_url200_response_dict = inspect_site_crawl_url200_response_instance.to_dict()
# create an instance of InspectSiteCrawlUrl200Response from a dict
inspect_site_crawl_url200_response_from_dict = InspectSiteCrawlUrl200Response.from_dict(inspect_site_crawl_url200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


