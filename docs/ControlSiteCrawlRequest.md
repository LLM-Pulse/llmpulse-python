# ControlSiteCrawlRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**action** | **str** |  | 
**max_rps** | **float** |  | [optional] 
**finalize_partial** | **bool** |  | [optional] [default to True]

## Example

```python
from llmpulse.models.control_site_crawl_request import ControlSiteCrawlRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ControlSiteCrawlRequest from a JSON string
control_site_crawl_request_instance = ControlSiteCrawlRequest.from_json(json)
# print the JSON string representation of the object
print(ControlSiteCrawlRequest.to_json())

# convert the object into a dict
control_site_crawl_request_dict = control_site_crawl_request_instance.to_dict()
# create an instance of ControlSiteCrawlRequest from a dict
control_site_crawl_request_from_dict = ControlSiteCrawlRequest.from_dict(control_site_crawl_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


