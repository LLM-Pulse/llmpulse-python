# RunSiteCrawlExtractions200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**ok** | **bool** |  | [optional] 
**pages_scanned** | **int** |  | [optional] 
**matches_extracted** | **int** |  | [optional] 
**matches_by_slug** | **object** |  | [optional] 
**rows_written** | **int** |  | [optional] 
**artifact_key** | **str** |  | [optional] 
**samples** | **List[object]** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.run_site_crawl_extractions200_response import RunSiteCrawlExtractions200Response

# TODO update the JSON string below
json = "{}"
# create an instance of RunSiteCrawlExtractions200Response from a JSON string
run_site_crawl_extractions200_response_instance = RunSiteCrawlExtractions200Response.from_json(json)
# print the JSON string representation of the object
print(RunSiteCrawlExtractions200Response.to_json())

# convert the object into a dict
run_site_crawl_extractions200_response_dict = run_site_crawl_extractions200_response_instance.to_dict()
# create an instance of RunSiteCrawlExtractions200Response from a dict
run_site_crawl_extractions200_response_from_dict = RunSiteCrawlExtractions200Response.from_dict(run_site_crawl_extractions200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


