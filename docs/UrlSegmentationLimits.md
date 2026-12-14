# UrlSegmentationLimits


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_dimensions** | **int** |  | [optional] 
**max_rules** | **int** |  | [optional] 
**used_dimensions** | **int** |  | [optional] 
**remaining_dimensions** | **int** |  | [optional] 
**multiple_dimensions_allowed** | **bool** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_limits import UrlSegmentationLimits

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationLimits from a JSON string
url_segmentation_limits_instance = UrlSegmentationLimits.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationLimits.to_json())

# convert the object into a dict
url_segmentation_limits_dict = url_segmentation_limits_instance.to_dict()
# create an instance of UrlSegmentationLimits from a dict
url_segmentation_limits_from_dict = UrlSegmentationLimits.from_dict(url_segmentation_limits_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


