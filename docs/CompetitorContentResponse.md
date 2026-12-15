# CompetitorContentResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**page** | **int** |  | 
**per_page** | **int** |  | 
**total** | **int** | Rows matching the filters across every page | 
**request_id** | **str** |  | 
**var_from** | **date** |  | 
**to** | **date** |  | 
**competitor_id** | **int** |  | 
**cited** | **bool** |  | 
**kpis** | [**CompetitorContentKpis**](CompetitorContentKpis.md) |  | 
**competitors** | [**List[CompetitorContentSiteStatus]**](CompetitorContentSiteStatus.md) |  | 
**total_pages** | **int** |  | 
**data** | [**List[CompetitorContentPage]**](CompetitorContentPage.md) |  | 
**app_url** | **str** |  | 

## Example

```python
from llmpulse.models.competitor_content_response import CompetitorContentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorContentResponse from a JSON string
competitor_content_response_instance = CompetitorContentResponse.from_json(json)
# print the JSON string representation of the object
print(CompetitorContentResponse.to_json())

# convert the object into a dict
competitor_content_response_dict = competitor_content_response_instance.to_dict()
# create an instance of CompetitorContentResponse from a dict
competitor_content_response_from_dict = CompetitorContentResponse.from_dict(competitor_content_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


