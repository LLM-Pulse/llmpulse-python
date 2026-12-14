# CreateSiteCrawlExtractionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**name** | **str** |  | 
**slug** | **str** |  | [optional] 
**extractor_type** | **str** |  | 
**expression** | **str** |  | 
**attribute_name** | **str** |  | [optional] 
**group_index** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.create_site_crawl_extraction_request import CreateSiteCrawlExtractionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSiteCrawlExtractionRequest from a JSON string
create_site_crawl_extraction_request_instance = CreateSiteCrawlExtractionRequest.from_json(json)
# print the JSON string representation of the object
print(CreateSiteCrawlExtractionRequest.to_json())

# convert the object into a dict
create_site_crawl_extraction_request_dict = create_site_crawl_extraction_request_instance.to_dict()
# create an instance of CreateSiteCrawlExtractionRequest from a dict
create_site_crawl_extraction_request_from_dict = CreateSiteCrawlExtractionRequest.from_dict(create_site_crawl_extraction_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


