# UrlSegmentationCondition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** |  | 
**op** | **str** |  | 
**value** | **object** | String literal/regex pattern, or non-negative integer when field is depth. Deliberately untyped so generated clients accept either shape. | 

## Example

```python
from llmpulse.models.url_segmentation_condition import UrlSegmentationCondition

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationCondition from a JSON string
url_segmentation_condition_instance = UrlSegmentationCondition.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationCondition.to_json())

# convert the object into a dict
url_segmentation_condition_dict = url_segmentation_condition_instance.to_dict()
# create an instance of UrlSegmentationCondition from a dict
url_segmentation_condition_from_dict = UrlSegmentationCondition.from_dict(url_segmentation_condition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


