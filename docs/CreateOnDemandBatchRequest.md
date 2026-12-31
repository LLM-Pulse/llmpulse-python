# CreateOnDemandBatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompts** | **List[str]** | Non-empty array of prompt strings to execute. | 
**models** | **List[str]** | Non-empty array of AI models to execute for each prompt. | 
**runs** | **int** | Independent executions per prompt and model (1 to 10, default 1). | [optional] 
**country_code** | **str** | 2-letter ISO country code (default US). | [optional] 
**language_code** | **str** | ISO language code such as &#x60;en&#x60; (default), &#x60;es&#x60; or &#x60;pt-br&#x60;. Only Google AI Mode, Google AI Overviews, Gemini, Claude, DeepSeek and Mistral use it, and Grok when the batch has a location; the other models answer in the language of the prompt. | [optional] 
**project_id** | **int** | Optional project ID to run brand and competitor mention detection against the project&#39;s configured matchers. | [optional] 
**location_id** | **int** | Optional saved tracking location ID belonging to project_id. | [optional] 
**location** | [**CreateOnDemandBatchRequestLocation**](CreateOnDemandBatchRequestLocation.md) |  | [optional] 
**brand** | [**CreateOnDemandBatchRequestBrand**](CreateOnDemandBatchRequestBrand.md) |  | [optional] 
**competitors** | [**List[CreateOnDemandBatchRequestCompetitorsInner]**](CreateOnDemandBatchRequestCompetitorsInner.md) | Optional stateless list of up to 25 competitors for mention matching (REST also accepts plain strings). Cannot be combined with project_id. | [optional] 
**webhook_url** | **str** | Optional public HTTPS URL notified when the batch finishes, signed with the &#x60;webhook_secret&#x60; returned by this call. | [optional] 
**metadata** | **Dict[str, object]** | Optional custom JSON object echoed back on batch reads and webhooks (max 8 KB). | [optional] 
**idempotency_key** | **str** | Optional idempotency key if not passed in the Idempotency-Key header. | [optional] 

## Example

```python
from llmpulse.models.create_on_demand_batch_request import CreateOnDemandBatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOnDemandBatchRequest from a JSON string
create_on_demand_batch_request_instance = CreateOnDemandBatchRequest.from_json(json)
# print the JSON string representation of the object
print(CreateOnDemandBatchRequest.to_json())

# convert the object into a dict
create_on_demand_batch_request_dict = create_on_demand_batch_request_instance.to_dict()
# create an instance of CreateOnDemandBatchRequest from a dict
create_on_demand_batch_request_from_dict = CreateOnDemandBatchRequest.from_dict(create_on_demand_batch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


