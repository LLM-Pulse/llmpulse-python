# llmpulse.OnDemandAPIApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_on_demand_batch**](OnDemandAPIApi.md#create_on_demand_batch) | **POST** /on_demand/batches | Create an On-Demand batch
[**get_on_demand_batch**](OnDemandAPIApi.md#get_on_demand_batch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch
[**get_on_demand_batch_results**](OnDemandAPIApi.md#get_on_demand_batch_results) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results
[**get_on_demand_credits**](OnDemandAPIApi.md#get_on_demand_credits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog
[**list_on_demand_batches**](OnDemandAPIApi.md#list_on_demand_batches) | **GET** /on_demand/batches | List On-Demand batches


# **create_on_demand_batch**
> OnDemandBatchCreated create_on_demand_batch(create_on_demand_batch_request, idempotency_key=idempotency_key)

Create an On-Demand batch

Submits a batch of 1 to 1,000 prompt executions (`prompts × models × runs`) across any supported AI models without creating tracked project prompts. Atomically reserves monthly On-Demand credits, dispatches items asynchronously, refunds failed or unanswered items automatically, and notifies an optional `webhook_url` and any project `on_demand_batch.completed` webhook subscriptions upon completion. The `webhook_url` callback is a POST with the `{event, occurred_at, project_id, batch_id, data}` body and the `X-LLMPulse-Event`, `X-LLMPulse-Delivery` and `X-LLMPulse-Signature` headers; verify the signature with the `webhook_secret` returned by this call. A callback that does not answer 2xx is tried again, up to 5 attempts in total over about 7 minutes. Supply an `Idempotency-Key` header (or `idempotency_key` body field) to safely deduplicate retries; a replay returns `200 OK` with `replayed=true`. Requires a `read_write` account-wide API key, the Scale plan or above with the On-Demand API switched on for the account by our team, and On-Demand credits. Besides a read-only key, a 403 answers an account without the On-Demand API (`ERR_PLAN_REQUIRED`), a project-scoped key (`ERR_KEY_PROJECT_SCOPED`), a team member without the On-Demand API permission (`ERR_INSUFFICIENT_PERMISSION`) and a white-label portal host (`ERR_INTEGRATION_UNAVAILABLE`). Past 60 write requests a minute per key, the call answers 429 (`ERR_RATE_LIMITED`) with `Retry-After`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.create_on_demand_batch_request import CreateOnDemandBatchRequest
from llmpulse.models.on_demand_batch_created import OnDemandBatchCreated
from llmpulse.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.llmpulse.ai/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = llmpulse.Configuration(
    host = "https://api.llmpulse.ai/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = llmpulse.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with llmpulse.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = llmpulse.OnDemandAPIApi(api_client)
    create_on_demand_batch_request = llmpulse.CreateOnDemandBatchRequest() # CreateOnDemandBatchRequest | 
    idempotency_key = 'idempotency_key_example' # str | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. (optional)

    try:
        # Create an On-Demand batch
        api_response = api_instance.create_on_demand_batch(create_on_demand_batch_request, idempotency_key=idempotency_key)
        print("The response of OnDemandAPIApi->create_on_demand_batch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OnDemandAPIApi->create_on_demand_batch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_on_demand_batch_request** | [**CreateOnDemandBatchRequest**](CreateOnDemandBatchRequest.md)|  | 
 **idempotency_key** | **str**| Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. | [optional] 

### Return type

[**OnDemandBatchCreated**](OnDemandBatchCreated.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted and queued for execution |  -  |
**200** | Idempotent replay of an existing batch |  -  |
**401** | Authentication failed |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_on_demand_batch**
> GetOnDemandBatch200Response get_on_demand_batch(id)

Get an On-Demand batch

Returns the current status, item progress counts, credit accounting (reserved, charged, refunded), metadata, and timestamps of one On-Demand batch. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_on_demand_batch200_response import GetOnDemandBatch200Response
from llmpulse.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.llmpulse.ai/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = llmpulse.Configuration(
    host = "https://api.llmpulse.ai/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = llmpulse.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with llmpulse.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = llmpulse.OnDemandAPIApi(api_client)
    id = 56 # int | 

    try:
        # Get an On-Demand batch
        api_response = api_instance.get_on_demand_batch(id)
        print("The response of OnDemandAPIApi->get_on_demand_batch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OnDemandAPIApi->get_on_demand_batch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**GetOnDemandBatch200Response**](GetOnDemandBatch200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_on_demand_batch_results**
> GetOnDemandBatchResults200Response get_on_demand_batch_results(id, model=model, status=status, page=page, per_page=per_page, output=output)

Get On-Demand batch results

Returns paginated item-level results for one On-Demand batch, including raw AI answers, cited URLs, query fan-outs, shopping products, local businesses, ads, optional brand/competitor mention analysis, and per-item credit settlement state. Supports `output=flat` and `output=csv`. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_on_demand_batch_results200_response import GetOnDemandBatchResults200Response
from llmpulse.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.llmpulse.ai/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = llmpulse.Configuration(
    host = "https://api.llmpulse.ai/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = llmpulse.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with llmpulse.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = llmpulse.OnDemandAPIApi(api_client)
    id = 56 # int | 
    model = 'model_example' # str | Filter results to one AI model. (optional)
    status = 'status_example' # str | Filter results by item execution status. (optional)
    page = 56 # int |  (optional)
    per_page = 56 # int | Max 100 (default 50). (optional)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # Get On-Demand batch results
        api_response = api_instance.get_on_demand_batch_results(id, model=model, status=status, page=page, per_page=per_page, output=output)
        print("The response of OnDemandAPIApi->get_on_demand_batch_results:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OnDemandAPIApi->get_on_demand_batch_results: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **model** | **str**| Filter results to one AI model. | [optional] 
 **status** | **str**| Filter results by item execution status. | [optional] 
 **page** | **int**|  | [optional] 
 **per_page** | **int**| Max 100 (default 50). | [optional] 
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GetOnDemandBatchResults200Response**](GetOnDemandBatchResults200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_on_demand_credits**
> GetOnDemandCredits200Response get_on_demand_credits()

Get On-Demand credit balance and model catalog

Returns the account's On-Demand API credit balance (enabled status, allowance, used, reserved, remaining, overage and soft-cap flag) together with the full catalog of supported AI models and their credit multipliers (1x core, 2x commerce, 4x premium). Credits come from two sources, and the totals add both. Credit-pack credits belong to the current billing period of the pack subscription (`pack_period_start` to `pack_period_end`, one month at a time for a yearly pack). A pack bought partway through a period gets the share of the period left. Credits agreed with sales (`monthly_allowance`) renew every calendar month (`month`, `resets_at`). New batches use pack credits first. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_on_demand_credits200_response import GetOnDemandCredits200Response
from llmpulse.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.llmpulse.ai/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = llmpulse.Configuration(
    host = "https://api.llmpulse.ai/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = llmpulse.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with llmpulse.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = llmpulse.OnDemandAPIApi(api_client)

    try:
        # Get On-Demand credit balance and model catalog
        api_response = api_instance.get_on_demand_credits()
        print("The response of OnDemandAPIApi->get_on_demand_credits:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OnDemandAPIApi->get_on_demand_credits: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetOnDemandCredits200Response**](GetOnDemandCredits200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_on_demand_batches**
> ListOnDemandBatches200Response list_on_demand_batches(status=status, project_id=project_id, page=page, per_page=per_page, output=output)

List On-Demand batches

Lists the account's On-Demand API batches newest first, with status, progress counts, reserved/charged/refunded credits, and timestamps. Supports `output=flat` and `output=csv`. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.list_on_demand_batches200_response import ListOnDemandBatches200Response
from llmpulse.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.llmpulse.ai/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = llmpulse.Configuration(
    host = "https://api.llmpulse.ai/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = llmpulse.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with llmpulse.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = llmpulse.OnDemandAPIApi(api_client)
    status = 'status_example' # str | Filter by batch status. (optional)
    project_id = 56 # int | Filter batches linked to this project ID. (optional)
    page = 56 # int |  (optional)
    per_page = 56 # int | Max 100 (default 20). (optional)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List On-Demand batches
        api_response = api_instance.list_on_demand_batches(status=status, project_id=project_id, page=page, per_page=per_page, output=output)
        print("The response of OnDemandAPIApi->list_on_demand_batches:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OnDemandAPIApi->list_on_demand_batches: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **str**| Filter by batch status. | [optional] 
 **project_id** | **int**| Filter batches linked to this project ID. | [optional] 
 **page** | **int**|  | [optional] 
 **per_page** | **int**| Max 100 (default 20). | [optional] 
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**ListOnDemandBatches200Response**](ListOnDemandBatches200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

