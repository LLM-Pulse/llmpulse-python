# llmpulse.LocationsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_location**](LocationsApi.md#create_location) | **POST** /locations | Create a location
[**delete_location**](LocationsApi.md#delete_location) | **DELETE** /locations/{id} | Delete a location
[**find_location**](LocationsApi.md#find_location) | **GET** /locations/lookup | Look up candidate locations
[**list_locations**](LocationsApi.md#list_locations) | **GET** /dimensions/locations | List locations
[**update_location**](LocationsApi.md#update_location) | **PATCH** /locations/{id} | Rename a location


# **create_location**
> LocationResponse create_location(location_create_request)

Create a location

Saves a city as a tracking location in a project from either a city name query or explicit coordinates. kind is optional and only accepts city for now. When a query matches several ambiguous places, returns 422 ERR_LOCATION_AMBIGUOUS with the candidates list in error.meta.candidates. Coordinates, kind and country_code are fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.location_create_request import LocationCreateRequest
from llmpulse.models.location_response import LocationResponse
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
    api_instance = llmpulse.LocationsApi(api_client)
    location_create_request = llmpulse.LocationCreateRequest() # LocationCreateRequest | 

    try:
        # Create a location
        api_response = api_instance.create_location(location_create_request)
        print("The response of LocationsApi->create_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LocationsApi->create_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **location_create_request** | [**LocationCreateRequest**](LocationCreateRequest.md)|  | 

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Location saved |  -  |
**401** | Authentication failed |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_location**
> LocationDeleteResponse delete_location(project_id, id, delete_prompts=delete_prompts)

Delete a location

Discards a saved tracking location from a project. When tracked prompts still belong to the location, returns 409 ERR_LOCATION_IN_USE with error.meta.prompts_count unless delete_prompts=true is passed to delete those prompts first. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.location_delete_response import LocationDeleteResponse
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
    api_instance = llmpulse.LocationsApi(api_client)
    project_id = 56 # int | Project ID
    id = 56 # int | Saved location ID
    delete_prompts = False # bool | When true, also deletes tracked prompts attached to this location before discarding it (optional) (default to False)

    try:
        # Delete a location
        api_response = api_instance.delete_location(project_id, id, delete_prompts=delete_prompts)
        print("The response of LocationsApi->delete_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LocationsApi->delete_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **id** | **int**| Saved location ID | 
 **delete_prompts** | **bool**| When true, also deletes tracked prompts attached to this location before discarding it | [optional] [default to False]

### Return type

[**LocationDeleteResponse**](LocationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Location deleted |  -  |
**401** | Authentication failed |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**409** | Location is still used by tracked prompts (ERR_LOCATION_IN_USE) |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **find_location**
> LocationLookupResponse find_location(project_id, query, country_code=country_code)

Look up candidate locations

Searches for candidate cities matching a query string and returns up to six normalized candidates in the canonical location format without saving them. Pass an optional country_code to narrow matches to one supported country. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.location_lookup_response import LocationLookupResponse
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
    api_instance = llmpulse.LocationsApi(api_client)
    project_id = 56 # int | Project ID
    query = 'query_example' # str | City name to search for (at least 2 characters)
    country_code = 'country_code_example' # str | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) (optional)

    try:
        # Look up candidate locations
        api_response = api_instance.find_location(project_id, query, country_code=country_code)
        print("The response of LocationsApi->find_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LocationsApi->find_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **query** | **str**| City name to search for (at least 2 characters) | 
 **country_code** | **str**| Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) | [optional] 

### Return type

[**LocationLookupResponse**](LocationLookupResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Candidate locations |  -  |
**401** | Authentication failed |  -  |
**403** | Access forbidden |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_locations**
> LocationsListResponse list_locations(project_id, country_code=country_code, output=output)

List locations

Lists the saved tracking locations for a project, optionally narrowed by country_code, together with each location's tracked prompt count. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.locations_list_response import LocationsListResponse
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
    api_instance = llmpulse.LocationsApi(api_client)
    project_id = 56 # int | Project ID
    country_code = 'country_code_example' # str | One ISO country code or a comma-separated list (e.g. US,GB,DE) (optional)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List locations
        api_response = api_instance.list_locations(project_id, country_code=country_code, output=output)
        print("The response of LocationsApi->list_locations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LocationsApi->list_locations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **country_code** | **str**| One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] 
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**LocationsListResponse**](LocationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Saved tracking locations |  -  |
**401** | Authentication failed |  -  |
**403** | Access forbidden |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_location**
> LocationResponse update_location(id, location_update_request)

Rename a location

Renames a saved tracking location. Only label can be changed; coordinates, kind and country_code remain fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.location_response import LocationResponse
from llmpulse.models.location_update_request import LocationUpdateRequest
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
    api_instance = llmpulse.LocationsApi(api_client)
    id = 56 # int | Saved location ID
    location_update_request = llmpulse.LocationUpdateRequest() # LocationUpdateRequest | 

    try:
        # Rename a location
        api_response = api_instance.update_location(id, location_update_request)
        print("The response of LocationsApi->update_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LocationsApi->update_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Saved location ID | 
 **location_update_request** | [**LocationUpdateRequest**](LocationUpdateRequest.md)|  | 

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Location renamed |  -  |
**401** | Authentication failed |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

