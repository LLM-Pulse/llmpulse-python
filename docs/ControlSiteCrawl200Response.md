# ControlSiteCrawl200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**action** | **str** |  | 
**status** | **str** |  | 
**result** | **object** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.control_site_crawl200_response import ControlSiteCrawl200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ControlSiteCrawl200Response from a JSON string
control_site_crawl200_response_instance = ControlSiteCrawl200Response.from_json(json)
# print the JSON string representation of the object
print(ControlSiteCrawl200Response.to_json())

# convert the object into a dict
control_site_crawl200_response_dict = control_site_crawl200_response_instance.to_dict()
# create an instance of ControlSiteCrawl200Response from a dict
control_site_crawl200_response_from_dict = ControlSiteCrawl200Response.from_dict(control_site_crawl200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


