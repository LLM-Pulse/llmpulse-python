# UrlSegmentationDimension


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**scope** | **str** |  | [optional] 
**strip_www** | **bool** |  | [optional] 
**other_label** | **str** |  | [optional] 
**rules** | [**List[UrlSegmentationRule]**](UrlSegmentationRule.md) |  | [optional] 
**dsl_source** | **str** |  | [optional] 
**version** | **int** |  | [optional] 
**rule_count** | **int** |  | [optional] 
**position** | **int** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_dimension import UrlSegmentationDimension

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationDimension from a JSON string
url_segmentation_dimension_instance = UrlSegmentationDimension.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationDimension.to_json())

# convert the object into a dict
url_segmentation_dimension_dict = url_segmentation_dimension_instance.to_dict()
# create an instance of UrlSegmentationDimension from a dict
url_segmentation_dimension_from_dict = UrlSegmentationDimension.from_dict(url_segmentation_dimension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


