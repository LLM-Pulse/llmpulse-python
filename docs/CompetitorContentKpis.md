# CompetitorContentKpis


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new_pages** | **int** |  | 
**publishing** | **int** |  | 
**cited** | **int** |  | 
**monitored** | **int** |  | 
**total_competitors** | **int** |  | 

## Example

```python
from llmpulse.models.competitor_content_kpis import CompetitorContentKpis

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorContentKpis from a JSON string
competitor_content_kpis_instance = CompetitorContentKpis.from_json(json)
# print the JSON string representation of the object
print(CompetitorContentKpis.to_json())

# convert the object into a dict
competitor_content_kpis_dict = competitor_content_kpis_instance.to_dict()
# create an instance of CompetitorContentKpis from a dict
competitor_content_kpis_from_dict = CompetitorContentKpis.from_dict(competitor_content_kpis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


