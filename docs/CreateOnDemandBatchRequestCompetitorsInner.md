# CreateOnDemandBatchRequestCompetitorsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**domains** | **List[str]** | Domains whose citations count as this competitor&#39;s, matched like the brand&#39;s &#x60;domains&#x60;. Only the first 10 are used. | [optional] 
**aliases** | **List[str]** | Other names of the competitor. Only the first 10 are used; any others are dropped without an error. | [optional] 

## Example

```python
from llmpulse.models.create_on_demand_batch_request_competitors_inner import CreateOnDemandBatchRequestCompetitorsInner

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOnDemandBatchRequestCompetitorsInner from a JSON string
create_on_demand_batch_request_competitors_inner_instance = CreateOnDemandBatchRequestCompetitorsInner.from_json(json)
# print the JSON string representation of the object
print(CreateOnDemandBatchRequestCompetitorsInner.to_json())

# convert the object into a dict
create_on_demand_batch_request_competitors_inner_dict = create_on_demand_batch_request_competitors_inner_instance.to_dict()
# create an instance of CreateOnDemandBatchRequestCompetitorsInner from a dict
create_on_demand_batch_request_competitors_inner_from_dict = CreateOnDemandBatchRequestCompetitorsInner.from_dict(create_on_demand_batch_request_competitors_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


