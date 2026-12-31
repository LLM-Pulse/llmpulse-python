# CreateOnDemandBatchRequestLocation

Optional inline geographic location (city, district, region, country_code, latitude, longitude, radius_m, kind, timezone, label). `latitude` and `longitude` are required when the batch includes ChatGPT, Google AI Mode, Google AI Overviews or Gemini; for Grok and Claude a `city` is enough. It does not set the country of the batch, so send the top-level `country_code` too. Only models that answer from a location accept one (ChatGPT, Google AI Mode, Google AI Overviews, Gemini, Grok and Claude); any other model in the batch is refused with `ERR_INVALID_PARAM` (reason `location_unsupported_model`).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**city** | **str** |  | [optional] 
**district** | **str** |  | [optional] 
**region** | **str** |  | [optional] 
**country_code** | **str** | Country of the place. It does not replace the top-level &#x60;country_code&#x60;, which defaults to US. | [optional] 
**latitude** | **float** |  | [optional] 
**longitude** | **float** |  | [optional] 
**radius_m** | **int** |  | [optional] 
**kind** | **str** | One of &#x60;city&#x60; (default), &#x60;neighborhood&#x60; or &#x60;point&#x60;. | [optional] 
**timezone** | **str** | IANA time zone, e.g. &#x60;Europe/Madrid&#x60;. | [optional] 
**label** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.create_on_demand_batch_request_location import CreateOnDemandBatchRequestLocation

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOnDemandBatchRequestLocation from a JSON string
create_on_demand_batch_request_location_instance = CreateOnDemandBatchRequestLocation.from_json(json)
# print the JSON string representation of the object
print(CreateOnDemandBatchRequestLocation.to_json())

# convert the object into a dict
create_on_demand_batch_request_location_dict = create_on_demand_batch_request_location_instance.to_dict()
# create an instance of CreateOnDemandBatchRequestLocation from a dict
create_on_demand_batch_request_location_from_dict = CreateOnDemandBatchRequestLocation.from_dict(create_on_demand_batch_request_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


