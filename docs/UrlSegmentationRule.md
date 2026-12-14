# UrlSegmentationRule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**slug** | **str** |  | [optional] 
**color** | **str** |  | [optional] 
**clauses** | **List[List[UrlSegmentationCondition]]** |  | 

## Example

```python
from llmpulse.models.url_segmentation_rule import UrlSegmentationRule

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationRule from a JSON string
url_segmentation_rule_instance = UrlSegmentationRule.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationRule.to_json())

# convert the object into a dict
url_segmentation_rule_dict = url_segmentation_rule_instance.to_dict()
# create an instance of UrlSegmentationRule from a dict
url_segmentation_rule_from_dict = UrlSegmentationRule.from_dict(url_segmentation_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


