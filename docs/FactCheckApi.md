# llmpulse.FactCheckApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_fact_check_finding**](FactCheckApi.md#get_fact_check_finding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above)
[**get_fact_check_summary**](FactCheckApi.md#get_fact_check_summary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above)
[**list_fact_check_facts**](FactCheckApi.md#list_fact_check_facts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above)
[**list_fact_check_findings**](FactCheckApi.md#list_fact_check_findings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above)
[**list_fact_check_sheets**](FactCheckApi.md#list_fact_check_sheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above)


# **get_fact_check_finding**
> FactCheckFindingResponse get_fact_check_finding(id, project_id, range=range, var_from=var_from, to=to)

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, explanation (why it is wrong) with the evidence quote and URL from the brand's site, the fact it contradicts, answers in the window that repeat it and their share of the answers checked, answers per AI model and the five latest example answers (claim, quote, prompt, model, app_url), all time. pages lists the cited pages that state the error, each with its verdict, quote, ownership (owned, competitor or third_party) and action (update_page, request_correction or publish_correction); pages_checked is false while they are still being read. series is the share per tracking period over the window, and fix_impact, once the finding is marked fixed, compares how often answers repeated it in the 30 days before the fix and since (share null when no answer was checked in that span). series is empty and fix_impact null for a not_error finding. A fact sheet's finding is read with that sheet's results, and fact_sheet names the sheet (null for a finding of the checks against the website). An id the project does not show, or any id while Fact Check is off, returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.fact_check_finding_response import FactCheckFindingResponse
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
    api_instance = llmpulse.FactCheckApi(api_client)
    id = 56 # int | The finding id from GET /fact_check/findings
    project_id = 56 # int | Project ID
    range = 56 # int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    var_from = '2013-10-20' # date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
    to = '2013-10-20' # date | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)

    try:
        # Get a Fact Check finding (Scale plan or above)
        api_response = api_instance.get_fact_check_finding(id, project_id, range=range, var_from=var_from, to=to)
        print("The response of FactCheckApi->get_fact_check_finding:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FactCheckApi->get_fact_check_finding: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The finding id from GET /fact_check/findings | 
 **project_id** | **int**| Project ID | 
 **range** | **int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] 
 **var_from** | **date**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] 
 **to** | **date**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] 

### Return type

[**FactCheckFindingResponse**](FactCheckFindingResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The finding |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_fact_check_summary**
> FactCheckSummaryResponse get_fact_check_summary(project_id, fact_sheet_id=fact_sheet_id, range=range, var_from=var_from, to=to, model=model)

Fact Check summary (Scale plan or above)

Whether Fact Check is on for the project and, over the window, the accuracy: the percentage of checked AI answers that hold no confirmed error about the brand (null until an answer was checked), with answers_checked and answers_with_error, and the accuracy per tracking period (accuracy_series, granularity day, week or month from the account tracking cadence). findings counts the findings with answers in the window by status: confirmed errors, partly_true claims (true only for some plans or cases, counted against nothing) and not_error (reviewed as correct); pages_stating_errors counts the cited pages that state a confirmed error. Fact Check reads facts from the brand's own website and checks AI answers against them; a second pass against the live site confirms each error before it counts. first_results_at is null until the first check finished, and first_check counts its progress; answers_waiting and findings_verifying count the work still queued. Those three cover the fact sheet named by fact_sheet_id, or the checks against the website without it, whatever the window or model; model narrows every other count to one AI model. With enabled false (Fact Check is off for the project) every count is zero and accuracy null. fact_sheet_id reads one fact sheet (GET /fact_check/sheets) instead of the checks against the website: every count is that sheet's, fact_sheet names it, and facts_status, facts_refreshed_at and first_results_at, which describe the website, are null. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.fact_check_summary_response import FactCheckSummaryResponse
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
    api_instance = llmpulse.FactCheckApi(api_client)
    project_id = 56 # int | Project ID
    fact_sheet_id = 56 # int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    range = 56 # int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    var_from = '2013-10-20' # date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
    to = '2013-10-20' # date | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
    model = 'model_example' # str | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)

    try:
        # Fact Check summary (Scale plan or above)
        api_response = api_instance.get_fact_check_summary(project_id, fact_sheet_id=fact_sheet_id, range=range, var_from=var_from, to=to, model=model)
        print("The response of FactCheckApi->get_fact_check_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FactCheckApi->get_fact_check_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] 
 **range** | **int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] 
 **var_from** | **date**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] 
 **to** | **date**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] 
 **model** | **str**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] 

### Return type

[**FactCheckSummaryResponse**](FactCheckSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Fact Check summary |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_fact_check_facts**
> FactCheckFactsResponse list_fact_check_facts(project_id, fact_sheet_id=fact_sheet_id, status=status, output=output)

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand's team (team true; origin customer_edit when reworded, with the site's wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team's fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet's facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.fact_check_facts_response import FactCheckFactsResponse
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
    api_instance = llmpulse.FactCheckApi(api_client)
    project_id = 56 # int | Project ID
    fact_sheet_id = 56 # int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    status = 'status_example' # str | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. (optional)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Fact Check facts (Scale plan or above)
        api_response = api_instance.list_fact_check_facts(project_id, fact_sheet_id=fact_sheet_id, status=status, output=output)
        print("The response of FactCheckApi->list_fact_check_facts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FactCheckApi->list_fact_check_facts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] 
 **status** | **str**| active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. | [optional] 
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**FactCheckFactsResponse**](FactCheckFactsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The project&#39;s facts |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_fact_check_findings**
> FactCheckFindingsResponse list_fact_check_findings(project_id, fact_sheet_id=fact_sheet_id, range=range, var_from=var_from, to=to, status=status, model=model, fixed=fixed, page=page, per_page=per_page, output=output)

List Fact Check findings (Scale plan or above)

The findings with answers in the window: wrong statements AI answers make about the brand, each grouping every answer that repeats it. Each row carries the title (what the answers say), the truth (from the brand's facts), topic, severity (high for pricing, plans and policies, medium for product and coverage, low otherwise), answers in the window, share (percentage of the answers checked in the window that repeat it), last_seen_at, fixed_at (when someone marked its source fixed in the app), own_site (a page of the brand's own site states it, so the fix is on that site), fact_id and app_url. status confirmed (default) lists the errors a second pass against the live site confirmed; partly_true lists claims true only for some plans or cases; not_error lists the ones reviewed as correct. The most serious come first, then the most repeated. fixed=true or false keeps only the findings marked fixed or not; model keeps only the answers of one AI model, for answers and share alike. A finding whose fact the brand's team turned off is left out. fact_sheet_id lists one fact sheet's findings (GET /fact_check/sheets) instead of the checks against the website; a fact sheet's findings are always high severity. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.fact_check_findings_response import FactCheckFindingsResponse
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
    api_instance = llmpulse.FactCheckApi(api_client)
    project_id = 56 # int | Project ID
    fact_sheet_id = 56 # int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    range = 56 # int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    var_from = '2013-10-20' # date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
    to = '2013-10-20' # date | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
    status = 'confirmed' # str | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. (optional) (default to 'confirmed')
    model = 'model_example' # str | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)
    fixed = True # bool | true: only findings marked fixed; false: only those not marked fixed. Omit for both. (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Fact Check findings (Scale plan or above)
        api_response = api_instance.list_fact_check_findings(project_id, fact_sheet_id=fact_sheet_id, range=range, var_from=var_from, to=to, status=status, model=model, fixed=fixed, page=page, per_page=per_page, output=output)
        print("The response of FactCheckApi->list_fact_check_findings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FactCheckApi->list_fact_check_findings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] 
 **range** | **int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] 
 **var_from** | **date**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] 
 **to** | **date**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] 
 **status** | **str**| confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [optional] [default to &#39;confirmed&#39;]
 **model** | **str**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] 
 **fixed** | **bool**| true: only findings marked fixed; false: only those not marked fixed. Omit for both. | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**FactCheckFindingsResponse**](FactCheckFindingsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated findings |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_fact_check_sheets**
> FactCheckSheetsResponse list_fact_check_sheets(project_id, status=status, page=page, per_page=per_page, output=output)

List Fact Check fact sheets (Scale plan or above)

The project's fact sheets. A fact sheet holds the facts the brand's team set for one subject, such as its results for a period, a product launch, a policy or an event, and checks the answers to one collection's prompts against them instead of against the facts read from the website. status draft sheets check nothing yet; active sheets check answers from checks_from until checks_until, or until another sheet of the same collection replaces them; archived sheets keep their results. period is null when the facts are simply true now. Each row counts its accepted facts, the answers it checked to date and its confirmed errors. Active sheets come first, then drafts, then archived ones, the latest first. Pass an id as fact_sheet_id to GET /fact_check/summary, /fact_check/findings or /fact_check/facts for its results. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example

* Bearer Authentication (BearerAuth):

```python
import llmpulse
from llmpulse.models.fact_check_sheets_response import FactCheckSheetsResponse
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
    api_instance = llmpulse.FactCheckApi(api_client)
    project_id = 56 # int | Project ID
    status = 'status_example' # str | draft, active or archived. Omit for all three. (optional)
    page = 1 # int |  (optional) (default to 1)
    per_page = 20 # int |  (optional) (default to 20)
    output = 'output_example' # str | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

    try:
        # List Fact Check fact sheets (Scale plan or above)
        api_response = api_instance.list_fact_check_sheets(project_id, status=status, page=page, per_page=per_page, output=output)
        print("The response of FactCheckApi->list_fact_check_sheets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FactCheckApi->list_fact_check_sheets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_id** | **int**| Project ID | 
 **status** | **str**| draft, active or archived. Omit for all three. | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **per_page** | **int**|  | [optional] [default to 20]
 **output** | **str**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**FactCheckSheetsResponse**](FactCheckSheetsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The project&#39;s fact sheets |  -  |
**401** | Authentication failed |  -  |
**403** | Endpoint requires a higher plan tier |  -  |
**404** | Resource not found |  -  |
**422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

