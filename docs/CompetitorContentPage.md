# CompetitorContentPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**competitor_id** | **int** |  | 
**competitor_name** | **str** |  | 
**host** | **str** |  | 
**url** | **str** |  | 
**first_seen_at** | **datetime** |  | 
**lastmod** | **date** |  | 
**cited** | **bool** |  | 
**citations_count** | **int** |  | 
**source_id** | **int** |  | 
**app_url** | **str** |  | 

## Example

```python
from llmpulse.models.competitor_content_page import CompetitorContentPage

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorContentPage from a JSON string
competitor_content_page_instance = CompetitorContentPage.from_json(json)
# print the JSON string representation of the object
print(CompetitorContentPage.to_json())

# convert the object into a dict
competitor_content_page_dict = competitor_content_page_instance.to_dict()
# create an instance of CompetitorContentPage from a dict
competitor_content_page_from_dict = CompetitorContentPage.from_dict(competitor_content_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


