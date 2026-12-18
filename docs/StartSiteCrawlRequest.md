# StartSiteCrawlRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**start_url** | **str** |  | [optional] 
**mode** | **str** |  | [optional] 
**render_mode** | **str** |  | [optional] 
**max_rendered_urls** | **int** |  | [optional] 
**max_urls** | **int** |  | [optional] 
**max_depth** | **int** |  | [optional] 
**max_rps** | **float** |  | [optional] 
**adaptive_speed** | **bool** |  | [optional] 
**respect_robots_txt** | **bool** |  | [optional] 
**capture_html_archive** | **bool** |  | [optional] 
**user_agent** | **str** |  | [optional] 
**virtual_robots_txt** | **str** |  | [optional] 
**seed_urls** | **List[str]** |  | [optional] 

## Example

```python
from llmpulse.models.start_site_crawl_request import StartSiteCrawlRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StartSiteCrawlRequest from a JSON string
start_site_crawl_request_instance = StartSiteCrawlRequest.from_json(json)
# print the JSON string representation of the object
print(StartSiteCrawlRequest.to_json())

# convert the object into a dict
start_site_crawl_request_dict = start_site_crawl_request_instance.to_dict()
# create an instance of StartSiteCrawlRequest from a dict
start_site_crawl_request_from_dict = StartSiteCrawlRequest.from_dict(start_site_crawl_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


