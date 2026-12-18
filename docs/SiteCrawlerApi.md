# llmpulse.SiteCrawlerApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**compare_site_crawls**](SiteCrawlerApi.md#compare_site_crawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs
[**control_site_crawl**](SiteCrawlerApi.md#control_site_crawl) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run
[**create_site_crawl_export**](SiteCrawlerApi.md#create_site_crawl_export) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export
[**create_site_crawl_extraction**](SiteCrawlerApi.md#create_site_crawl_extraction) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction
[**delete_site_crawl_extraction**](SiteCrawlerApi.md#delete_site_crawl_extraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction
[**get_site_crawl**](SiteCrawlerApi.md#get_site_crawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary
[**get_site_crawl_export**](SiteCrawlerApi.md#get_site_crawl_export) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status &amp; download URL
[**get_site_crawl_inlinks**](SiteCrawlerApi.md#get_site_crawl_inlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL
[**get_site_crawl_issues**](SiteCrawlerApi.md#get_site_crawl_issues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff)
[**get_site_crawl_live_telemetry**](SiteCrawlerApi.md#get_site_crawl_live_telemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry
[**get_site_crawl_logs_join**](SiteCrawlerApi.md#get_site_crawl_logs_join) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report
[**get_site_crawl_page_content**](SiteCrawlerApi.md#get_site_crawl_page_content) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff)
[**get_site_crawl_segments**](SiteCrawlerApi.md#get_site_crawl_segments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment
[**get_site_crawl_structure**](SiteCrawlerApi.md#get_site_crawl_structure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report
[**inspect_site_crawl_url**](SiteCrawlerApi.md#inspect_site_crawl_url) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier)
[**list_site_crawl_extractions**](SiteCrawlerApi.md#list_site_crawl_extractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions
[**list_site_crawls**](SiteCrawlerApi.md#list_site_crawls) | **GET** /site_crawls | List Site Crawler runs
[**query_site_crawl_urls**](SiteCrawlerApi.md#query_site_crawl_urls) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs
[**run_site_crawl_extractions**](SiteCrawlerApi.md#run_site_crawl_extractions) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive
[**start_site_crawl**](SiteCrawlerApi.md#start_site_crawl) | **POST** /site_crawls | Start a Site Crawler run


# **compare_site_crawls**
> CompareSiteCrawls200Response compare_site_crawls(id, project_id, base_run_id=base_run_id, sample_limit=sample_limit)

Compare two Site Crawler runs

Compares a crawl run against `base_run_id` (defaults to `previous`), returning executive deltas, robots.txt diff and sample URL transitions.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.compare_site_crawls200_response import CompareSiteCrawls200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    base_run_id = 'previous' # str |  (optional) (default to 'previous')
    sample_limit = 25 # int |  (optional) (default to 25)

    try:
        # Compare two Site Crawler runs
        api_response = api_instance.compare_site_crawls(id, project_id, base_run_id=base_run_id, sample_limit=sample_limit)
        print("The response of SiteCrawlerApi->compare_site_crawls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->compare_site_crawls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **base_run_id** | **str**|  | [optional] [default to &#39;previous&#39;]
 **sample_limit** | **int**|  | [optional] [default to 25]

### Return type

[**CompareSiteCrawls200Response**](CompareSiteCrawls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **control_site_crawl**
> ControlSiteCrawl200Response control_site_crawl(id, control_site_crawl_request)

Control an active Site Crawler run

Sends a live control command (`pause`, `resume`, `cancel`, or `speed`) to an active crawl run.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.control_site_crawl200_response import ControlSiteCrawl200Response
from llmpulse.models.control_site_crawl_request import ControlSiteCrawlRequest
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    control_site_crawl_request = llmpulse.ControlSiteCrawlRequest() # ControlSiteCrawlRequest | 

    try:
        # Control an active Site Crawler run
        api_response = api_instance.control_site_crawl(id, control_site_crawl_request)
        print("The response of SiteCrawlerApi->control_site_crawl:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->control_site_crawl: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **control_site_crawl_request** | [**ControlSiteCrawlRequest**](ControlSiteCrawlRequest.md)|  | 

### Return type

[**ControlSiteCrawl200Response**](ControlSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_site_crawl_export**
> CreateSiteCrawlExport201Response create_site_crawl_export(id, create_site_crawl_export_request)

Create a Site Crawler bulk export

Creates an async (or inline for small files) bulk export in Parquet or gzipped CSV format.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.create_site_crawl_export201_response import CreateSiteCrawlExport201Response
from llmpulse.models.create_site_crawl_export_request import CreateSiteCrawlExportRequest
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    create_site_crawl_export_request = llmpulse.CreateSiteCrawlExportRequest() # CreateSiteCrawlExportRequest | 

    try:
        # Create a Site Crawler bulk export
        api_response = api_instance.create_site_crawl_export(id, create_site_crawl_export_request)
        print("The response of SiteCrawlerApi->create_site_crawl_export:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->create_site_crawl_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **create_site_crawl_export_request** | [**CreateSiteCrawlExportRequest**](CreateSiteCrawlExportRequest.md)|  | 

### Return type

[**CreateSiteCrawlExport201Response**](CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_site_crawl_extraction**
> CreateSiteCrawlExtraction201Response create_site_crawl_extraction(create_site_crawl_extraction_request)

Create a custom Site Crawler extraction

Creates a project custom extraction rule (`css`, `regex`, or `jsonld`).

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.create_site_crawl_extraction201_response import CreateSiteCrawlExtraction201Response
from llmpulse.models.create_site_crawl_extraction_request import CreateSiteCrawlExtractionRequest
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    create_site_crawl_extraction_request = llmpulse.CreateSiteCrawlExtractionRequest() # CreateSiteCrawlExtractionRequest | 

    try:
        # Create a custom Site Crawler extraction
        api_response = api_instance.create_site_crawl_extraction(create_site_crawl_extraction_request)
        print("The response of SiteCrawlerApi->create_site_crawl_extraction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->create_site_crawl_extraction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_site_crawl_extraction_request** | [**CreateSiteCrawlExtractionRequest**](CreateSiteCrawlExtractionRequest.md)|  | 

### Return type

[**CreateSiteCrawlExtraction201Response**](CreateSiteCrawlExtraction201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_site_crawl_extraction**
> DeleteSiteCrawlExtraction200Response delete_site_crawl_extraction(id, project_id)

Delete a custom Site Crawler extraction

Permanently deletes a custom extraction rule belonging to the project.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.delete_site_crawl_extraction200_response import DeleteSiteCrawlExtraction200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 56 # int | 
    project_id = 56 # int | Project ID

    try:
        # Delete a custom Site Crawler extraction
        api_response = api_instance.delete_site_crawl_extraction(id, project_id)
        print("The response of SiteCrawlerApi->delete_site_crawl_extraction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->delete_site_crawl_extraction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **project_id** | **int**| Project ID | 

### Return type

[**DeleteSiteCrawlExtraction200Response**](DeleteSiteCrawlExtraction200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Deleted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl**
> GetSiteCrawl200Response get_site_crawl(id, project_id, include_overview=include_overview, logs_days=logs_days)

Get a Site Crawler run summary

Returns the complete summary for one crawl run (or `latest`), including category Health Scores, robots.txt diff and optional overview distributions.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl200_response import GetSiteCrawl200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | Crawl run numeric ID or `latest`.
    project_id = 56 # int | Project ID
    include_overview = True # bool |  (optional) (default to True)
    logs_days = 30 # int |  (optional) (default to 30)

    try:
        # Get a Site Crawler run summary
        api_response = api_instance.get_site_crawl(id, project_id, include_overview=include_overview, logs_days=logs_days)
        print("The response of SiteCrawlerApi->get_site_crawl:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Crawl run numeric ID or &#x60;latest&#x60;. | 
 **project_id** | **int**| Project ID | 
 **include_overview** | **bool**|  | [optional] [default to True]
 **logs_days** | **int**|  | [optional] [default to 30]

### Return type

[**GetSiteCrawl200Response**](GetSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_export**
> CreateSiteCrawlExport201Response get_site_crawl_export(id, export_id, project_id)

Get Site Crawler export status & download URL

Returns the current status, row count, file size and a fresh download URL for an export.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.create_site_crawl_export201_response import CreateSiteCrawlExport201Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    export_id = 'export_id_example' # str | 
    project_id = 56 # int | Project ID

    try:
        # Get Site Crawler export status & download URL
        api_response = api_instance.get_site_crawl_export(id, export_id, project_id)
        print("The response of SiteCrawlerApi->get_site_crawl_export:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **export_id** | **str**|  | 
 **project_id** | **int**| Project ID | 

### Return type

[**CreateSiteCrawlExport201Response**](CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_inlinks**
> GetSiteCrawlInlinks200Response get_site_crawl_inlinks(id, project_id, url_id=url_id, path=path, limit=limit, offset=offset, output=output)

List internal body inlinks for a URL

Lists internal body inlinks pointing to a target URL. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_inlinks200_response import GetSiteCrawlInlinks200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    url_id = 'url_id_example' # str |  (optional)
    path = 'path_example' # str |  (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List internal body inlinks for a URL
        api_response = api_instance.get_site_crawl_inlinks(id, project_id, url_id=url_id, path=path, limit=limit, offset=offset, output=output)
        print("The response of SiteCrawlerApi->get_site_crawl_inlinks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_inlinks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **url_id** | **str**|  | [optional] 
 **path** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GetSiteCrawlInlinks200Response**](GetSiteCrawlInlinks200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_issues**
> GetSiteCrawlIssues200Response get_site_crawl_issues(id, project_id, compare_run_id=compare_run_id, issue_code=issue_code, state=state, logs_days=logs_days, limit=limit, offset=offset, output=output)

List Site Crawler issues (5-state diff)

Lists issues detected in a crawl run with optional 5-state diff against `compare_run_id`. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_issues200_response import GetSiteCrawlIssues200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    compare_run_id = 'compare_run_id_example' # str |  (optional)
    issue_code = 'issue_code_example' # str |  (optional)
    state = 'state_example' # str |  (optional)
    logs_days = 30 # int |  (optional) (default to 30)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Site Crawler issues (5-state diff)
        api_response = api_instance.get_site_crawl_issues(id, project_id, compare_run_id=compare_run_id, issue_code=issue_code, state=state, logs_days=logs_days, limit=limit, offset=offset, output=output)
        print("The response of SiteCrawlerApi->get_site_crawl_issues:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_issues: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **compare_run_id** | **str**|  | [optional] 
 **issue_code** | **str**|  | [optional] 
 **state** | **str**|  | [optional] 
 **logs_days** | **int**|  | [optional] [default to 30]
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GetSiteCrawlIssues200Response**](GetSiteCrawlIssues200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_live_telemetry**
> GetSiteCrawlLiveTelemetry200Response get_site_crawl_live_telemetry(id, project_id)

Get live Site Crawler telemetry

Returns a real-time telemetry snapshot for an active or recently finished crawl run.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_live_telemetry200_response import GetSiteCrawlLiveTelemetry200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID

    try:
        # Get live Site Crawler telemetry
        api_response = api_instance.get_site_crawl_live_telemetry(id, project_id)
        print("The response of SiteCrawlerApi->get_site_crawl_live_telemetry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_live_telemetry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 

### Return type

[**GetSiteCrawlLiveTelemetry200Response**](GetSiteCrawlLiveTelemetry200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_logs_join**
> GetSiteCrawlLogsJoin200Response get_site_crawl_logs_join(id, project_id, logs_days=logs_days, sample_limit=sample_limit)

Get Crawl x Logs cross-join report

Cross-joins crawled pages with Agent Analytics server logs to measure bot coverage, crawl waste and orphan URLs.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_logs_join200_response import GetSiteCrawlLogsJoin200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    logs_days = 30 # int |  (optional) (default to 30)
    sample_limit = 25 # int |  (optional) (default to 25)

    try:
        # Get Crawl x Logs cross-join report
        api_response = api_instance.get_site_crawl_logs_join(id, project_id, logs_days=logs_days, sample_limit=sample_limit)
        print("The response of SiteCrawlerApi->get_site_crawl_logs_join:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_logs_join: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **logs_days** | **int**|  | [optional] [default to 30]
 **sample_limit** | **int**|  | [optional] [default to 25]

### Return type

[**GetSiteCrawlLogsJoin200Response**](GetSiteCrawlLogsJoin200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_page_content**
> GetSiteCrawlPageContent200Response get_site_crawl_page_content(id, project_id, url_id=url_id, path=path, content_format=content_format, source=source, diff_mode=diff_mode, max_chars=max_chars, compare_run_id=compare_run_id)

Fetch archived page Markdown or HTML (+ optional diff)

Reads a single crawled page from the 30-day HTML archive (`source=raw` or `source=rendered`), returning clean Markdown (`content_format=markdown`) or HTML, plus an optional unified diff against `compare_run_id` (`diff_mode=previous_run`) or between raw HTTP and JavaScript-rendered HTML (`diff_mode=raw_vs_rendered`).

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_page_content200_response import GetSiteCrawlPageContent200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    url_id = 'url_id_example' # str |  (optional)
    path = 'path_example' # str |  (optional)
    content_format = 'markdown' # str |  (optional) (default to 'markdown')
    source = 'raw' # str |  (optional) (default to 'raw')
    diff_mode = 'diff_mode_example' # str |  (optional)
    max_chars = 12000 # int |  (optional) (default to 12000)
    compare_run_id = 'compare_run_id_example' # str |  (optional)

    try:
        # Fetch archived page Markdown or HTML (+ optional diff)
        api_response = api_instance.get_site_crawl_page_content(id, project_id, url_id=url_id, path=path, content_format=content_format, source=source, diff_mode=diff_mode, max_chars=max_chars, compare_run_id=compare_run_id)
        print("The response of SiteCrawlerApi->get_site_crawl_page_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_page_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **url_id** | **str**|  | [optional] 
 **path** | **str**|  | [optional] 
 **content_format** | **str**|  | [optional] [default to &#39;markdown&#39;]
 **source** | **str**|  | [optional] [default to &#39;raw&#39;]
 **diff_mode** | **str**|  | [optional] 
 **max_chars** | **int**|  | [optional] [default to 12000]
 **compare_run_id** | **str**|  | [optional] 

### Return type

[**GetSiteCrawlPageContent200Response**](GetSiteCrawlPageContent200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_segments**
> GetSiteCrawlSegments200Response get_site_crawl_segments(id, project_id, dimension_id=dimension_id, logs_days=logs_days, output=output)

Get Site Crawler metrics by URL Segment

Evaluates a project's Shared URL Segmentation dimension against the crawl run. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_segments200_response import GetSiteCrawlSegments200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    dimension_id = 56 # int |  (optional)
    logs_days = 30 # int |  (optional) (default to 30)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # Get Site Crawler metrics by URL Segment
        api_response = api_instance.get_site_crawl_segments(id, project_id, dimension_id=dimension_id, logs_days=logs_days, output=output)
        print("The response of SiteCrawlerApi->get_site_crawl_segments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_segments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **dimension_id** | **int**|  | [optional] 
 **logs_days** | **int**|  | [optional] [default to 30]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GetSiteCrawlSegments200Response**](GetSiteCrawlSegments200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_site_crawl_structure**
> GetSiteCrawlStructure200Response get_site_crawl_structure(id, project_id, section=section, compare_run_id=compare_run_id, logs_days=logs_days, limit=limit, offset=offset, output=output)

Get Site Crawler structure report

Returns one structural diagnostics table selected via `section`. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.get_site_crawl_structure200_response import GetSiteCrawlStructure200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    section = 'robots' # str |  (optional) (default to 'robots')
    compare_run_id = 'compare_run_id_example' # str |  (optional)
    logs_days = 30 # int |  (optional) (default to 30)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # Get Site Crawler structure report
        api_response = api_instance.get_site_crawl_structure(id, project_id, section=section, compare_run_id=compare_run_id, logs_days=logs_days, limit=limit, offset=offset, output=output)
        print("The response of SiteCrawlerApi->get_site_crawl_structure:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->get_site_crawl_structure: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **section** | **str**|  | [optional] [default to &#39;robots&#39;]
 **compare_run_id** | **str**|  | [optional] 
 **logs_days** | **int**|  | [optional] [default to 30]
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**GetSiteCrawlStructure200Response**](GetSiteCrawlStructure200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **inspect_site_crawl_url**
> InspectSiteCrawlUrl200Response inspect_site_crawl_url(id, project_id, url_id=url_id, url=url, path=path, logs_days=logs_days)

Inspect a single crawled URL (360-degree dossier)

Returns the complete 360-degree diagnostic dossier for one URL identified by `url_id`, `url`, or `path`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.inspect_site_crawl_url200_response import InspectSiteCrawlUrl200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    project_id = 56 # int | Project ID
    url_id = 'url_id_example' # str |  (optional)
    url = 'url_example' # str |  (optional)
    path = 'path_example' # str |  (optional)
    logs_days = 30 # int |  (optional) (default to 30)

    try:
        # Inspect a single crawled URL (360-degree dossier)
        api_response = api_instance.inspect_site_crawl_url(id, project_id, url_id=url_id, url=url, path=path, logs_days=logs_days)
        print("The response of SiteCrawlerApi->inspect_site_crawl_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->inspect_site_crawl_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **project_id** | **int**| Project ID | 
 **url_id** | **str**|  | [optional] 
 **url** | **str**|  | [optional] 
 **path** | **str**|  | [optional] 
 **logs_days** | **int**|  | [optional] [default to 30]

### Return type

[**InspectSiteCrawlUrl200Response**](InspectSiteCrawlUrl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_site_crawl_extractions**
> ListSiteCrawlExtractions200Response list_site_crawl_extractions(project_id, output=output)

List custom Site Crawler extractions

Lists custom extraction rules configured for the project. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.list_site_crawl_extractions200_response import ListSiteCrawlExtractions200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    project_id = 56 # int | Project ID
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List custom Site Crawler extractions
        api_response = api_instance.list_site_crawl_extractions(project_id, output=output)
        print("The response of SiteCrawlerApi->list_site_crawl_extractions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->list_site_crawl_extractions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**ListSiteCrawlExtractions200Response**](ListSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_site_crawls**
> ListSiteCrawls200Response list_site_crawls(project_id, limit=limit, output=output)

List Site Crawler runs

Lists Site Crawler runs for the specified project in reverse chronological order, along with non-secret crawler configuration and the account monthly URL crawl envelope. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.list_site_crawls200_response import ListSiteCrawls200Response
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    project_id = 56 # int | Project ID
    limit = 50 # int |  (optional) (default to 50)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Site Crawler runs
        api_response = api_instance.list_site_crawls(project_id, limit=limit, output=output)
        print("The response of SiteCrawlerApi->list_site_crawls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->list_site_crawls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **limit** | **int**|  | [optional] [default to 50]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**ListSiteCrawls200Response**](ListSiteCrawls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **query_site_crawl_urls**
> QuerySiteCrawlUrls200Response query_site_crawl_urls(id, query_site_crawl_urls_request, output=output)

Query crawled URLs

Read-only POST endpoint that queries crawled URLs using structured AND/OR filters, presets, or natural-language queries. Supports `output=flat` and `output=csv`.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.query_site_crawl_urls200_response import QuerySiteCrawlUrls200Response
from llmpulse.models.query_site_crawl_urls_request import QuerySiteCrawlUrlsRequest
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    query_site_crawl_urls_request = llmpulse.QuerySiteCrawlUrlsRequest() # QuerySiteCrawlUrlsRequest | 
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # Query crawled URLs
        api_response = api_instance.query_site_crawl_urls(id, query_site_crawl_urls_request, output=output)
        print("The response of SiteCrawlerApi->query_site_crawl_urls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->query_site_crawl_urls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **query_site_crawl_urls_request** | [**QuerySiteCrawlUrlsRequest**](QuerySiteCrawlUrlsRequest.md)|  | 
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**QuerySiteCrawlUrls200Response**](QuerySiteCrawlUrls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **run_site_crawl_extractions**
> RunSiteCrawlExtractions200Response run_site_crawl_extractions(id, run_site_crawl_extractions_request)

Re-run custom extractions on 30-day HTML archive

Scans archived raw or JavaScript-rendered HTML snapshots (`source=raw|rendered`) for the crawl run and regenerates custom extraction results.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.run_site_crawl_extractions200_response import RunSiteCrawlExtractions200Response
from llmpulse.models.run_site_crawl_extractions_request import RunSiteCrawlExtractionsRequest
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    id = 'id_example' # str | 
    run_site_crawl_extractions_request = llmpulse.RunSiteCrawlExtractionsRequest() # RunSiteCrawlExtractionsRequest | 

    try:
        # Re-run custom extractions on 30-day HTML archive
        api_response = api_instance.run_site_crawl_extractions(id, run_site_crawl_extractions_request)
        print("The response of SiteCrawlerApi->run_site_crawl_extractions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->run_site_crawl_extractions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **run_site_crawl_extractions_request** | [**RunSiteCrawlExtractionsRequest**](RunSiteCrawlExtractionsRequest.md)|  | 

### Return type

[**RunSiteCrawlExtractions200Response**](RunSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_site_crawl**
> StartSiteCrawl200Response start_site_crawl(start_site_crawl_request)

Start a Site Crawler run

Starts a new Site Crawler run for the project in `standard`, `list`, or `sitemap_only` mode with optional JavaScript rendering (`render_mode`: `off`, `smart`, or `full`). Pass `dry_run: true` to validate monthly crawl envelope usage and RPS caps without starting a crawl.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.start_site_crawl200_response import StartSiteCrawl200Response
from llmpulse.models.start_site_crawl_request import StartSiteCrawlRequest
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
    api_instance = llmpulse.SiteCrawlerApi(api_client)
    start_site_crawl_request = llmpulse.StartSiteCrawlRequest() # StartSiteCrawlRequest | 

    try:
        # Start a Site Crawler run
        api_response = api_instance.start_site_crawl(start_site_crawl_request)
        print("The response of SiteCrawlerApi->start_site_crawl:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SiteCrawlerApi->start_site_crawl: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_site_crawl_request** | [**StartSiteCrawlRequest**](StartSiteCrawlRequest.md)|  | 

### Return type

[**StartSiteCrawl200Response**](StartSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Crawl started |  -  |
**200** | Dry-run validation preview |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

