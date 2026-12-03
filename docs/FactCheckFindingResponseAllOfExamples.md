# FactCheckFindingResponseAllOfExamples


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answer_id** | **int** |  | [optional] 
**prompt_id** | **int** |  | [optional] 
**prompt** | **str** |  | [optional] 
**model** | **str** |  | [optional] 
**executed_at** | **datetime** |  | [optional] 
**claim** | **str** |  | [optional] 
**quote** | **str** | The words of the answer | [optional] 
**app_url** | **str** | The answer in the app | [optional] 

## Example

```python
from llmpulse.models.fact_check_finding_response_all_of_examples import FactCheckFindingResponseAllOfExamples

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingResponseAllOfExamples from a JSON string
fact_check_finding_response_all_of_examples_instance = FactCheckFindingResponseAllOfExamples.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingResponseAllOfExamples.to_json())

# convert the object into a dict
fact_check_finding_response_all_of_examples_dict = fact_check_finding_response_all_of_examples_instance.to_dict()
# create an instance of FactCheckFindingResponseAllOfExamples from a dict
fact_check_finding_response_all_of_examples_from_dict = FactCheckFindingResponseAllOfExamples.from_dict(fact_check_finding_response_all_of_examples_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


