# StartSiteCrawl200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**dry_run** | **bool** |  | 
**mode** | **str** |  | [optional] 
**render_mode** | **str** |  | [optional] 
**max_rendered_urls** | **int** |  | [optional] 
**start_url** | **str** |  | [optional] 
**max_urls** | **int** |  | [optional] 
**max_depth** | **int** |  | [optional] 
**max_rps** | **float** |  | [optional] 
**adaptive_speed** | **bool** |  | [optional] 
**respect_robots_txt** | **bool** |  | [optional] 
**capture_html_archive** | **bool** |  | [optional] 
**domain_verified** | **bool** |  | [optional] 
**domain_verification_method** | **str** |  | [optional] 
**effective_max_rps** | **float** |  | [optional] 
**envelope_used** | **int** |  | [optional] 
**envelope_limit** | **int** |  | [optional] 
**envelope_remaining** | **int** |  | [optional] 
**estimated_max_consumption** | **int** |  | [optional] 
**crawler_configured** | **bool** |  | [optional] 
**envelope** | **object** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.start_site_crawl200_response import StartSiteCrawl200Response

# TODO update the JSON string below
json = "{}"
# create an instance of StartSiteCrawl200Response from a JSON string
start_site_crawl200_response_instance = StartSiteCrawl200Response.from_json(json)
# print the JSON string representation of the object
print(StartSiteCrawl200Response.to_json())

# convert the object into a dict
start_site_crawl200_response_dict = start_site_crawl200_response_instance.to_dict()
# create an instance of StartSiteCrawl200Response from a dict
start_site_crawl200_response_from_dict = StartSiteCrawl200Response.from_dict(start_site_crawl200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


