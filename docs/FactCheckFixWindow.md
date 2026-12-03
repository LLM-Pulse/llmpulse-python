# FactCheckFixWindow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked** | **int** | Answers checked in that span | [optional] 
**share** | **float** | Percentage of them that repeat the finding; null when none was checked | [optional] 

## Example

```python
from llmpulse.models.fact_check_fix_window import FactCheckFixWindow

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFixWindow from a JSON string
fact_check_fix_window_instance = FactCheckFixWindow.from_json(json)
# print the JSON string representation of the object
print(FactCheckFixWindow.to_json())

# convert the object into a dict
fact_check_fix_window_dict = fact_check_fix_window_instance.to_dict()
# create an instance of FactCheckFixWindow from a dict
fact_check_fix_window_from_dict = FactCheckFixWindow.from_dict(fact_check_fix_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


