# RunSiteCrawlExtractionsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**source** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.run_site_crawl_extractions_request import RunSiteCrawlExtractionsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RunSiteCrawlExtractionsRequest from a JSON string
run_site_crawl_extractions_request_instance = RunSiteCrawlExtractionsRequest.from_json(json)
# print the JSON string representation of the object
print(RunSiteCrawlExtractionsRequest.to_json())

# convert the object into a dict
run_site_crawl_extractions_request_dict = run_site_crawl_extractions_request_instance.to_dict()
# create an instance of RunSiteCrawlExtractionsRequest from a dict
run_site_crawl_extractions_request_from_dict = RunSiteCrawlExtractionsRequest.from_dict(run_site_crawl_extractions_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


