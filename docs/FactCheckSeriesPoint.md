# FactCheckSeriesPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** | First day of the tracking period | 
**value** | **float** | Percentage, 0 to 100 | 

## Example

```python
from llmpulse.models.fact_check_series_point import FactCheckSeriesPoint

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSeriesPoint from a JSON string
fact_check_series_point_instance = FactCheckSeriesPoint.from_json(json)
# print the JSON string representation of the object
print(FactCheckSeriesPoint.to_json())

# convert the object into a dict
fact_check_series_point_dict = fact_check_series_point_instance.to_dict()
# create an instance of FactCheckSeriesPoint from a dict
fact_check_series_point_from_dict = FactCheckSeriesPoint.from_dict(fact_check_series_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


