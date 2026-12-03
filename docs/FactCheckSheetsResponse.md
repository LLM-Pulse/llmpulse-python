# FactCheckSheetsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] 
**page** | **int** |  | [optional] 
**per_page** | **int** |  | [optional] 
**total** | **int** |  | 
**data** | [**List[FactCheckSheet]**](FactCheckSheet.md) |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_sheets_response import FactCheckSheetsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSheetsResponse from a JSON string
fact_check_sheets_response_instance = FactCheckSheetsResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckSheetsResponse.to_json())

# convert the object into a dict
fact_check_sheets_response_dict = fact_check_sheets_response_instance.to_dict()
# create an instance of FactCheckSheetsResponse from a dict
fact_check_sheets_response_from_dict = FactCheckSheetsResponse.from_dict(fact_check_sheets_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


