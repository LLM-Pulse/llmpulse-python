# TrackingLocationCandidate

Unsaved candidate location returned by GET /locations/lookup or ERR_LOCATION_AMBIGUOUS

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**kind** | **str** |  | 
**latitude** | **float** |  | 
**longitude** | **float** |  | 
**radius_m** | **int** |  | 
**country_code** | **str** |  | 
**region** | **str** |  | 
**city** | **str** |  | 
**district** | **str** |  | 
**postal_code** | **str** |  | 
**timezone** | **str** |  | 

## Example

```python
from llmpulse.models.tracking_location_candidate import TrackingLocationCandidate

# TODO update the JSON string below
json = "{}"
# create an instance of TrackingLocationCandidate from a JSON string
tracking_location_candidate_instance = TrackingLocationCandidate.from_json(json)
# print the JSON string representation of the object
print(TrackingLocationCandidate.to_json())

# convert the object into a dict
tracking_location_candidate_dict = tracking_location_candidate_instance.to_dict()
# create an instance of TrackingLocationCandidate from a dict
tracking_location_candidate_from_dict = TrackingLocationCandidate.from_dict(tracking_location_candidate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


