# CreateOnDemandBatchRequestBrand

Optional stateless brand configuration for mention matching (REST also accepts a plain brand name string). Cannot be combined with project_id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**domains** | **List[str]** | Domains whose citations count as the brand&#39;s. Each covers its whole registrable domain, subdomains included (&#x60;blog.acme.com&#x60; counts citations of &#x60;acme.com&#x60; and &#x60;shop.acme.com&#x60; too), as a tracked project does by default. Only the first 10 are used; any others are dropped without an error. | [optional] 
**aliases** | **List[str]** | Other names of the brand. Only the first 10 are used; any others are dropped without an error. | [optional] 

## Example

```python
from llmpulse.models.create_on_demand_batch_request_brand import CreateOnDemandBatchRequestBrand

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOnDemandBatchRequestBrand from a JSON string
create_on_demand_batch_request_brand_instance = CreateOnDemandBatchRequestBrand.from_json(json)
# print the JSON string representation of the object
print(CreateOnDemandBatchRequestBrand.to_json())

# convert the object into a dict
create_on_demand_batch_request_brand_dict = create_on_demand_batch_request_brand_instance.to_dict()
# create an instance of CreateOnDemandBatchRequestBrand from a dict
create_on_demand_batch_request_brand_from_dict = CreateOnDemandBatchRequestBrand.from_dict(create_on_demand_batch_request_brand_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


