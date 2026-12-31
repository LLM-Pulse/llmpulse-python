# llmpulse.GEOAuditsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_url_readiness**](GEOAuditsApi.md#check_url_readiness) | **POST** /agent_readiness/check_url | Check a URL for Agent Readiness
[**compare_geo_audit_runs**](GEOAuditsApi.md#compare_geo_audit_runs) | **GET** /geo_audits/{id}/comparison | Compare two GEO audit runs
[**create_geo_audits**](GEOAuditsApi.md#create_geo_audits) | **POST** /geo_audits | Create GEO audits
[**delete_geo_audit**](GEOAuditsApi.md#delete_geo_audit) | **DELETE** /geo_audits/{id} | Delete (archive) a GEO audit
[**get_agent_readiness**](GEOAuditsApi.md#get_agent_readiness) | **GET** /agent_readiness | Get Agent Readiness snapshot
[**get_agent_simulation**](GEOAuditsApi.md#get_agent_simulation) | **GET** /agent_simulations/{id} | Get an Agent Simulation run and trace
[**get_geo_audit**](GEOAuditsApi.md#get_geo_audit) | **GET** /geo_audits/{id} | Get a GEO audit
[**get_geo_audit_run**](GEOAuditsApi.md#get_geo_audit_run) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence} | Get a GEO audit run
[**list_agent_readiness_pages**](GEOAuditsApi.md#list_agent_readiness_pages) | **GET** /agent_readiness/pages | List Agent Readiness page checks
[**list_agent_simulations**](GEOAuditsApi.md#list_agent_simulations) | **GET** /agent_simulations | List Agent Simulation runs
[**list_geo_alerts**](GEOAuditsApi.md#list_geo_alerts) | **GET** /geo_alerts | List GEO audit alerts
[**list_geo_audit_findings**](GEOAuditsApi.md#list_geo_audit_findings) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence}/findings | List the findings of a GEO audit run
[**list_geo_audit_issues**](GEOAuditsApi.md#list_geo_audit_issues) | **GET** /geo_audits/{geo_audit_id}/issues | List the issues of a GEO audit
[**list_geo_audit_runs**](GEOAuditsApi.md#list_geo_audit_runs) | **GET** /geo_audits/{geo_audit_id}/runs | List the runs of a GEO audit
[**list_geo_audits**](GEOAuditsApi.md#list_geo_audits) | **GET** /geo_audits | List GEO audits
[**run_agent_readiness**](GEOAuditsApi.md#run_agent_readiness) | **POST** /agent_readiness/scan | Run Agent Readiness scan
[**run_agent_simulation**](GEOAuditsApi.md#run_agent_simulation) | **POST** /agent_simulations | Launch an Agent Simulation run
[**run_geo_audit**](GEOAuditsApi.md#run_geo_audit) | **POST** /geo_audits/{geo_audit_id}/runs | Run a GEO audit now
[**update_geo_audit**](GEOAuditsApi.md#update_geo_audit) | **PATCH** /geo_audits/{id} | Update a GEO audit
[**update_geo_audit_issue**](GEOAuditsApi.md#update_geo_audit_issue) | **PATCH** /geo_audits/{geo_audit_id}/issues/{id} | Accept or reopen a GEO audit issue


# **check_url_readiness**
> AgentReadinessCheckUrlResponse check_url_readiness(agent_readiness_check_url_request)

Check a URL for Agent Readiness

Queues an ad-hoc Agent Readiness check for a single public HTTP or HTTPS URL in the project. Private, loopback and non-HTTP URLs are refused with 422 ERR_INVALID_PARAM. Up to 20 checks per project per hour and 100 per account per day (429 ERR_RATE_LIMITED). Requires a `read_write` scope API key.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_readiness_check_url_request import AgentReadinessCheckUrlRequest
from llmpulse.models.agent_readiness_check_url_response import AgentReadinessCheckUrlResponse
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    agent_readiness_check_url_request = llmpulse.AgentReadinessCheckUrlRequest() # AgentReadinessCheckUrlRequest | 

    try:
        # Check a URL for Agent Readiness
        api_response = api_instance.check_url_readiness(agent_readiness_check_url_request)
        print("The response of GEOAuditsApi->check_url_readiness:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->check_url_readiness: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agent_readiness_check_url_request** | [**AgentReadinessCheckUrlRequest**](AgentReadinessCheckUrlRequest.md)|  | 

### Return type

[**AgentReadinessCheckUrlResponse**](AgentReadinessCheckUrlResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Queued URL readiness check |  -  |
**403** | API key lacks write permission |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **compare_geo_audit_runs**
> GeoAuditComparison compare_geo_audit_runs(project_id, id, from_run=from_run, to_run=to_run)

Compare two GEO audit runs

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_comparison import GeoAuditComparison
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    id = 'id_example' # str | Audit id
    from_run = 56 # int | Run number to compare from (default the run before to_run) (optional)
    to_run = 56 # int | Run number to compare to (default the latest completed run) (optional)

    try:
        # Compare two GEO audit runs
        api_response = api_instance.compare_geo_audit_runs(project_id, id, from_run=from_run, to_run=to_run)
        print("The response of GEOAuditsApi->compare_geo_audit_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->compare_geo_audit_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **id** | **str**| Audit id | 
 **from_run** | **int**| Run number to compare from (default the run before to_run) | [optional] 
 **to_run** | **int**| Run number to compare to (default the latest completed run) | [optional] 

### Return type

[**GeoAuditComparison**](GeoAuditComparison.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The comparison |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_geo_audits**
> GeoAuditCreateResponse create_geo_audits(geo_audit_create_request)

Create GEO audits

Creates one audit per entry of audit_types (content_readiness or discoverability) and starts the first run of each (counts against the manual run limits: 6 per audit per hour, 200 per account per day). Retired types (agent_readiness, robots_txt, crawlability, schema, site_structure) are rejected with 422 ERR_INVALID_PARAM; use /agent_readiness endpoints instead. Creating an audit that was archived restores it with its history. Requires a `read_write` scope API key.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_create_request import GeoAuditCreateRequest
from llmpulse.models.geo_audit_create_response import GeoAuditCreateResponse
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    geo_audit_create_request = llmpulse.GeoAuditCreateRequest() # GeoAuditCreateRequest | 

    try:
        # Create GEO audits
        api_response = api_instance.create_geo_audits(geo_audit_create_request)
        print("The response of GEOAuditsApi->create_geo_audits:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->create_geo_audits: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **geo_audit_create_request** | [**GeoAuditCreateRequest**](GeoAuditCreateRequest.md)|  | 

### Return type

[**GeoAuditCreateResponse**](GeoAuditCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created audits |  -  |
**403** | API key lacks write permission |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_geo_audit**
> GeoAuditArchived delete_geo_audit(project_id, id)

Delete (archive) a GEO audit

Archives the audit. Requires a `read_write` scope API key and, for team members, delete permission on Agent Readiness.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_archived import GeoAuditArchived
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    id = 'id_example' # str | Audit id

    try:
        # Delete (archive) a GEO audit
        api_response = api_instance.delete_geo_audit(project_id, id)
        print("The response of GEOAuditsApi->delete_geo_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->delete_geo_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **id** | **str**| Audit id | 

### Return type

[**GeoAuditArchived**](GeoAuditArchived.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Archived |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_agent_readiness**
> AgentReadinessResponse get_agent_readiness(project_id, include_checks=include_checks, level=level, status=status)

Get Agent Readiness snapshot

Returns the latest completed (or in-flight) Agent Readiness scan for a project, including its 5-level progressive readiness score, grade, blocking check IDs for the next level, level breakdown, and individual checks.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_readiness_response import AgentReadinessResponse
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    include_checks = True # bool | Include the full checks array in the response (default true). (optional)
    level = 56 # int | Filter checks to one readiness level (1 Reachable through 5 Transactable). (optional)
    status = 'status_example' # str | Filter checks by status. (optional)

    try:
        # Get Agent Readiness snapshot
        api_response = api_instance.get_agent_readiness(project_id, include_checks=include_checks, level=level, status=status)
        print("The response of GEOAuditsApi->get_agent_readiness:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->get_agent_readiness: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **include_checks** | **bool**| Include the full checks array in the response (default true). | [optional] 
 **level** | **int**| Filter checks to one readiness level (1 Reachable through 5 Transactable). | [optional] 
 **status** | **str**| Filter checks by status. | [optional] 

### Return type

[**AgentReadinessResponse**](AgentReadinessResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Latest Agent Readiness snapshot |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_agent_simulation**
> AgentSimulationRunDetail get_agent_simulation(id, project_id)

Get an Agent Simulation run and trace

Returns a single Agent Simulation run and its ordered step-by-step trace. Requires Scale+ plan or above.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_simulation_run_detail import AgentSimulationRunDetail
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    id = 'id_example' # str | Simulation run public ID.
    project_id = 56 # int | Project ID

    try:
        # Get an Agent Simulation run and trace
        api_response = api_instance.get_agent_simulation(id, project_id)
        print("The response of GEOAuditsApi->get_agent_simulation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->get_agent_simulation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Simulation run public ID. | 
 **project_id** | **int**| Project ID | 

### Return type

[**AgentSimulationRunDetail**](AgentSimulationRunDetail.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Agent Simulation run detail with step trace |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_geo_audit**
> GeoAuditResponse get_geo_audit(project_id, id)

Get a GEO audit

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_response import GeoAuditResponse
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    id = 'id_example' # str | Audit id

    try:
        # Get a GEO audit
        api_response = api_instance.get_geo_audit(project_id, id)
        print("The response of GEOAuditsApi->get_geo_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->get_geo_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **id** | **str**| Audit id | 

### Return type

[**GeoAuditResponse**](GeoAuditResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The audit |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_geo_audit_run**
> GeoAuditRunDetail get_geo_audit_run(project_id, geo_audit_id, sequence)

Get a GEO audit run

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_run_detail import GeoAuditRunDetail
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    geo_audit_id = 'geo_audit_id_example' # str | Audit id
    sequence = 56 # int | Run number within the audit

    try:
        # Get a GEO audit run
        api_response = api_instance.get_geo_audit_run(project_id, geo_audit_id, sequence)
        print("The response of GEOAuditsApi->get_geo_audit_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->get_geo_audit_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **geo_audit_id** | **str**| Audit id | 
 **sequence** | **int**| Run number within the audit | 

### Return type

[**GeoAuditRunDetail**](GeoAuditRunDetail.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The run with its result |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_agent_readiness_pages**
> AgentReadinessPageCheckList list_agent_readiness_pages(project_id, source=source, status=status, page=page, per_page=per_page, output=output)

List Agent Readiness page checks

Lists sampled and ad-hoc Agent Readiness page checks for a project, newest first. Supports flat and CSV output.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_readiness_page_check_list import AgentReadinessPageCheckList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    source = 'source_example' # str | Filter by how the URL entered the check set. (optional)
    status = 'status_example' # str | Filter by page check status. (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Agent Readiness page checks
        api_response = api_instance.list_agent_readiness_pages(project_id, source=source, status=status, page=page, per_page=per_page, output=output)
        print("The response of GEOAuditsApi->list_agent_readiness_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_agent_readiness_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **source** | **str**| Filter by how the URL entered the check set. | [optional] 
 **status** | **str**| Filter by page check status. | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**AgentReadinessPageCheckList**](AgentReadinessPageCheckList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated Agent Readiness page checks |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_agent_simulations**
> AgentSimulationRunList list_agent_simulations(project_id, status=status, outcome=outcome, agent_profile=agent_profile, page=page, per_page=per_page, output=output)

List Agent Simulation runs

Lists synthetic Agent Simulation runs for a project, newest first. Requires Scale+ plan or above.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_simulation_run_list import AgentSimulationRunList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    status = 'status_example' # str | Filter by run status. (optional)
    outcome = 'outcome_example' # str | Filter by final simulation outcome. (optional)
    agent_profile = 'agent_profile_example' # str | Filter by model tier (`fast`, `standard`, `frontier`). (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Agent Simulation runs
        api_response = api_instance.list_agent_simulations(project_id, status=status, outcome=outcome, agent_profile=agent_profile, page=page, per_page=per_page, output=output)
        print("The response of GEOAuditsApi->list_agent_simulations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_agent_simulations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **status** | **str**| Filter by run status. | [optional] 
 **outcome** | **str**| Filter by final simulation outcome. | [optional] 
 **agent_profile** | **str**| Filter by model tier (&#x60;fast&#x60;, &#x60;standard&#x60;, &#x60;frontier&#x60;). | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**AgentSimulationRunList**](AgentSimulationRunList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated Agent Simulation runs |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_geo_alerts**
> GeoAlertList list_geo_alerts(project_id, audit_id=audit_id, page=page, per_page=per_page)

List GEO audit alerts

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_alert_list import GeoAlertList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    audit_id = 'audit_id_example' # str | Only alerts of this audit (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)

    try:
        # List GEO audit alerts
        api_response = api_instance.list_geo_alerts(project_id, audit_id=audit_id, page=page, per_page=per_page)
        print("The response of GEOAuditsApi->list_geo_alerts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_geo_alerts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **audit_id** | **str**| Only alerts of this audit | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]

### Return type

[**GeoAlertList**](GeoAlertList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated alerts |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_geo_audit_findings**
> GeoAuditFindingList list_geo_audit_findings(project_id, geo_audit_id, sequence, page=page, per_page=per_page, output=output)

List the findings of a GEO audit run

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_finding_list import GeoAuditFindingList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    geo_audit_id = 'geo_audit_id_example' # str | Audit id
    sequence = 56 # int | Run number within the audit
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List the findings of a GEO audit run
        api_response = api_instance.list_geo_audit_findings(project_id, geo_audit_id, sequence, page=page, per_page=per_page, output=output)
        print("The response of GEOAuditsApi->list_geo_audit_findings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_geo_audit_findings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **geo_audit_id** | **str**| Audit id | 
 **sequence** | **int**| Run number within the audit | 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GeoAuditFindingList**](GeoAuditFindingList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated findings |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_geo_audit_issues**
> GeoAuditIssueList list_geo_audit_issues(project_id, geo_audit_id, state=state, page=page, per_page=per_page)

List the issues of a GEO audit

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_issue_list import GeoAuditIssueList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    geo_audit_id = 'geo_audit_id_example' # str | Audit id
    state = 'state_example' # str | open means open and not accepted; default all (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)

    try:
        # List the issues of a GEO audit
        api_response = api_instance.list_geo_audit_issues(project_id, geo_audit_id, state=state, page=page, per_page=per_page)
        print("The response of GEOAuditsApi->list_geo_audit_issues:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_geo_audit_issues: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **geo_audit_id** | **str**| Audit id | 
 **state** | **str**| open means open and not accepted; default all | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]

### Return type

[**GeoAuditIssueList**](GeoAuditIssueList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated issues |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_geo_audit_runs**
> GeoAuditRunList list_geo_audit_runs(project_id, geo_audit_id, page=page, per_page=per_page, output=output)

List the runs of a GEO audit

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_run_list import GeoAuditRunList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    geo_audit_id = 'geo_audit_id_example' # str | Audit id
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List the runs of a GEO audit
        api_response = api_instance.list_geo_audit_runs(project_id, geo_audit_id, page=page, per_page=per_page, output=output)
        print("The response of GEOAuditsApi->list_geo_audit_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_geo_audit_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **geo_audit_id** | **str**| Audit id | 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GeoAuditRunList**](GeoAuditRunList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated runs |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_geo_audits**
> GeoAuditList list_geo_audits(project_id, audit_type=audit_type, status=status, cadence=cadence, page=page, per_page=per_page)

List GEO audits

Lists the project's audits, most recently updated first, including historical audits of retired types (agent_readiness, robots_txt, crawlability, schema, site_structure). Archived audits are left out unless status=archived.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_list import GeoAuditList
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    audit_type = 'audit_type_example' # str |  (optional)
    status = 'status_example' # str |  (optional)
    cadence = 'cadence_example' # str |  (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)

    try:
        # List GEO audits
        api_response = api_instance.list_geo_audits(project_id, audit_type=audit_type, status=status, cadence=cadence, page=page, per_page=per_page)
        print("The response of GEOAuditsApi->list_geo_audits:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->list_geo_audits: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **audit_type** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **cadence** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]

### Return type

[**GeoAuditList**](GeoAuditList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated audits |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **run_agent_readiness**
> AgentReadinessScanLaunchResponse run_agent_readiness(agent_readiness_scan_launch_request)

Run Agent Readiness scan

Queues a new Agent Readiness scan for the project domain, returning the queued scan immediately (or the existing in-flight scan when one is already running). Subject to a 15-minute cooldown, 6 manual scans per hour per project and 50 per day per account. Requires a `read_write` scope API key.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_readiness_scan_launch_request import AgentReadinessScanLaunchRequest
from llmpulse.models.agent_readiness_scan_launch_response import AgentReadinessScanLaunchResponse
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    agent_readiness_scan_launch_request = llmpulse.AgentReadinessScanLaunchRequest() # AgentReadinessScanLaunchRequest | 

    try:
        # Run Agent Readiness scan
        api_response = api_instance.run_agent_readiness(agent_readiness_scan_launch_request)
        print("The response of GEOAuditsApi->run_agent_readiness:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->run_agent_readiness: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agent_readiness_scan_launch_request** | [**AgentReadinessScanLaunchRequest**](AgentReadinessScanLaunchRequest.md)|  | 

### Return type

[**AgentReadinessScanLaunchResponse**](AgentReadinessScanLaunchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Queued Agent Readiness scan |  -  |
**403** | API key lacks write permission |  -  |
**422** | Invalid parameters |  -  |
**429** | Too many requests for this user or project; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **run_agent_simulation**
> AgentSimulationRunCreated run_agent_simulation(agent_simulation_create_request)

Launch an Agent Simulation run

Queues a synthetic Agent Simulation run against a public HTTP or HTTPS URL. Spends monthly simulation credits (`fast`: 1, `standard`: 5, `frontier`: 20; credits expire monthly with no rollover). Requires Scale+ plan or above and a `read_write` scope API key.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.agent_simulation_create_request import AgentSimulationCreateRequest
from llmpulse.models.agent_simulation_run_created import AgentSimulationRunCreated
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    agent_simulation_create_request = llmpulse.AgentSimulationCreateRequest() # AgentSimulationCreateRequest | 

    try:
        # Launch an Agent Simulation run
        api_response = api_instance.run_agent_simulation(agent_simulation_create_request)
        print("The response of GEOAuditsApi->run_agent_simulation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->run_agent_simulation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agent_simulation_create_request** | [**AgentSimulationCreateRequest**](AgentSimulationCreateRequest.md)|  | 

### Return type

[**AgentSimulationRunCreated**](AgentSimulationRunCreated.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Queued Agent Simulation run |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**422** | Invalid parameters |  -  |
**429** | Too many requests for this user or project; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **run_geo_audit**
> GeoAuditRunResponse run_geo_audit(project_id, geo_audit_id)

Run a GEO audit now

Starts a run of an active audit (content_readiness or discoverability) and returns it with status queued; poll GET /geo_audits/{geo_audit_id}/runs/{sequence} until status is completed, failed or unreachable. Retired audit types (agent_readiness, robots_txt, crawlability, schema, site_structure) return 422 ERR_INVALID_PARAM; use POST /agent_readiness/scan or POST /agent_readiness/check_url instead. Limited to 6 manual runs per audit per rolling hour and 200 per account per day (ERR_LIMIT_REACHED). Requires a `read_write` scope API key.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_run_response import GeoAuditRunResponse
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    project_id = 56 # int | Project ID
    geo_audit_id = 'geo_audit_id_example' # str | Audit id

    try:
        # Run a GEO audit now
        api_response = api_instance.run_geo_audit(project_id, geo_audit_id)
        print("The response of GEOAuditsApi->run_geo_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->run_geo_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **geo_audit_id** | **str**| Audit id | 

### Return type

[**GeoAuditRunResponse**](GeoAuditRunResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The new run |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_geo_audit**
> GeoAuditResponse update_geo_audit(id, geo_audit_update_request)

Update a GEO audit

Updates email alerts, status, or schedule on an audit. Retired audit types can only be paused, archived, or have email alerts toggled (rescheduling or resuming returns `422 ERR_INVALID_PARAM`). Current creatable audit types are one-off. Requires a `read_write` scope API key and, for team members, update permission on Agent Readiness (archiving also requires delete permission).

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_response import GeoAuditResponse
from llmpulse.models.geo_audit_update_request import GeoAuditUpdateRequest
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    id = 'id_example' # str | Audit id
    geo_audit_update_request = llmpulse.GeoAuditUpdateRequest() # GeoAuditUpdateRequest | 

    try:
        # Update a GEO audit
        api_response = api_instance.update_geo_audit(id, geo_audit_update_request)
        print("The response of GEOAuditsApi->update_geo_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->update_geo_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Audit id | 
 **geo_audit_update_request** | [**GeoAuditUpdateRequest**](GeoAuditUpdateRequest.md)|  | 

### Return type

[**GeoAuditResponse**](GeoAuditResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated audit |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_geo_audit_issue**
> GeoAuditIssueResponse update_geo_audit_issue(geo_audit_id, id, geo_audit_issue_update_request)

Accept or reopen a GEO audit issue

Requires a `read_write` scope API key and, for team members, update permission on Agent Readiness.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.geo_audit_issue_response import GeoAuditIssueResponse
from llmpulse.models.geo_audit_issue_update_request import GeoAuditIssueUpdateRequest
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
    api_instance = llmpulse.GEOAuditsApi(api_client)
    geo_audit_id = 'geo_audit_id_example' # str | Audit id
    id = 56 # int | Issue id
    geo_audit_issue_update_request = llmpulse.GeoAuditIssueUpdateRequest() # GeoAuditIssueUpdateRequest | 

    try:
        # Accept or reopen a GEO audit issue
        api_response = api_instance.update_geo_audit_issue(geo_audit_id, id, geo_audit_issue_update_request)
        print("The response of GEOAuditsApi->update_geo_audit_issue:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GEOAuditsApi->update_geo_audit_issue: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **geo_audit_id** | **str**| Audit id | 
 **id** | **int**| Issue id | 
 **geo_audit_issue_update_request** | [**GeoAuditIssueUpdateRequest**](GeoAuditIssueUpdateRequest.md)|  | 

### Return type

[**GeoAuditIssueResponse**](GeoAuditIssueResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated issue |  -  |
**403** | API key lacks write permission |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

