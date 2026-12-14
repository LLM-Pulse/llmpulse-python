# StartSiteCrawl201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run** | **object** |  | 
**envelope** | **object** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.start_site_crawl201_response import StartSiteCrawl201Response

# TODO update the JSON string below
json = "{}"
# create an instance of StartSiteCrawl201Response from a JSON string
start_site_crawl201_response_instance = StartSiteCrawl201Response.from_json(json)
# print the JSON string representation of the object
print(StartSiteCrawl201Response.to_json())

# convert the object into a dict
start_site_crawl201_response_dict = start_site_crawl201_response_instance.to_dict()
# create an instance of StartSiteCrawl201Response from a dict
start_site_crawl201_response_from_dict = StartSiteCrawl201Response.from_dict(start_site_crawl201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


