# wallet.ClubMembersApi

All URIs are relative to *https://api.wall.et*

Method | HTTP request | Description
------------- | ------------- | -------------
[**adjust_member_points**](ClubMembersApi.md#adjust_member_points) | **POST** /membership/member/{memberID}/points/adjust | Adjust a member&#39;s points
[**archive_member**](ClubMembersApi.md#archive_member) | **DELETE** /v2/membership/member/{id} | Archive Member
[**create_member**](ClubMembersApi.md#create_member) | **POST** /v2/membership/member | Create Member
[**fetch_member_by_id**](ClubMembersApi.md#fetch_member_by_id) | **GET** /v2/membership/member/{id} | Get Member
[**fetch_member_history_log**](ClubMembersApi.md#fetch_member_history_log) | **POST** /v2/membership/member/history/log | Get Member history
[**fetch_member_points_ledger**](ClubMembersApi.md#fetch_member_points_ledger) | **GET** /membership/member/{memberID}/points/ledger | Get a member&#39;s points history
[**fetch_member_redemption_log**](ClubMembersApi.md#fetch_member_redemption_log) | **POST** /v2/membership/member/redemption/log | Get Member redemption log
[**fetch_members_by_page**](ClubMembersApi.md#fetch_members_by_page) | **POST** /v2/membership/member/page | Get Members
[**fetch_members_count**](ClubMembersApi.md#fetch_members_count) | **GET** /v2/membership/member/count | Count Members
[**fetch_points_settings**](ClubMembersApi.md#fetch_points_settings) | **GET** /membership/points/settings | Get points settings
[**restore_member**](ClubMembersApi.md#restore_member) | **PATCH** /v2/membership/member/{id} | Restore Member
[**save_points_settings**](ClubMembersApi.md#save_points_settings) | **PUT** /membership/points/settings | Save points settings
[**search_members**](ClubMembersApi.md#search_members) | **POST** /v2/membership/member/search | Search for Members
[**update_member**](ClubMembersApi.md#update_member) | **PUT** /v2/membership/member/{id} | Update Member


# **adjust_member_points**
> WTPointsAdjustResult adjust_member_points(member_id, wt_points_adjust_params)

Adjust a member's points

Adds or removes points with a reason. A change that would take the balance below zero is refused, not floored. Sending the same `idempotencyKey` again returns the original result with `replayed: true`.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_points_adjust_params import WTPointsAdjustParams
from wallet.models.wt_points_adjust_result import WTPointsAdjustResult
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    member_id = 'member_id_example' # str | 
    wt_points_adjust_params = wallet.WTPointsAdjustParams() # WTPointsAdjustParams | 

    try:
        # Adjust a member's points
        api_response = api_instance.adjust_member_points(member_id, wt_points_adjust_params)
        print("The response of ClubMembersApi->adjust_member_points:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->adjust_member_points: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_id** | **str**|  | 
 **wt_points_adjust_params** | [**WTPointsAdjustParams**](WTPointsAdjustParams.md)|  | 

### Return type

[**WTPointsAdjustResult**](WTPointsAdjustResult.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**404** | Member not found |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **archive_member**
> WTMember archive_member(id)

Archive Member

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_member import WTMember
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    id = 'id_example' # str | 

    try:
        # Archive Member
        api_response = api_instance.archive_member(id)
        print("The response of ClubMembersApi->archive_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->archive_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**WTMember**](WTMember.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_member**
> WTMember create_member(wt_member_creation_params)

Create Member

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_member import WTMember
from wallet.models.wt_member_creation_params import WTMemberCreationParams
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    wt_member_creation_params = wallet.WTMemberCreationParams() # WTMemberCreationParams | 

    try:
        # Create Member
        api_response = api_instance.create_member(wt_member_creation_params)
        print("The response of ClubMembersApi->create_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->create_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_member_creation_params** | [**WTMemberCreationParams**](WTMemberCreationParams.md)|  | 

### Return type

[**WTMember**](WTMember.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**401** | Authentication Failed |  -  |
**409** | Duplicate Row Found |  -  |
**422** | Validation Failed |  -  |
**424** | Merchant Not Initialized |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_member_by_id**
> WTMember fetch_member_by_id(id)

Get Member

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_member import WTMember
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    id = 'id_example' # str | 

    try:
        # Get Member
        api_response = api_instance.fetch_member_by_id(id)
        print("The response of ClubMembersApi->fetch_member_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_member_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**WTMember**](WTMember.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_member_history_log**
> MSMemberHistoryPagination fetch_member_history_log(pagination_request_with_id_and_without_sort_options)

Get Member history

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.ms_member_history_pagination import MSMemberHistoryPagination
from wallet.models.pagination_request_with_id_and_without_sort_options import PaginationRequestWithIDAndWithoutSortOptions
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    pagination_request_with_id_and_without_sort_options = wallet.PaginationRequestWithIDAndWithoutSortOptions() # PaginationRequestWithIDAndWithoutSortOptions | 

    try:
        # Get Member history
        api_response = api_instance.fetch_member_history_log(pagination_request_with_id_and_without_sort_options)
        print("The response of ClubMembersApi->fetch_member_history_log:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_member_history_log: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagination_request_with_id_and_without_sort_options** | [**PaginationRequestWithIDAndWithoutSortOptions**](PaginationRequestWithIDAndWithoutSortOptions.md)|  | 

### Return type

[**MSMemberHistoryPagination**](MSMemberHistoryPagination.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_member_points_ledger**
> WTPointsLedgerPage fetch_member_points_ledger(member_id, page_num=page_num, page_size=page_size, start_date=start_date, end_date=end_date)

Get a member's points history

Every change to a member's points, newest first.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_points_ledger_page import WTPointsLedgerPage
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    member_id = 'member_id_example' # str | 
    page_num = 1 # int |  (optional) (default to 1)
    page_size = 25 # int |  (optional) (default to 25)
    start_date = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    end_date = '2013-10-20T19:20:30+01:00' # datetime |  (optional)

    try:
        # Get a member's points history
        api_response = api_instance.fetch_member_points_ledger(member_id, page_num=page_num, page_size=page_size, start_date=start_date, end_date=end_date)
        print("The response of ClubMembersApi->fetch_member_points_ledger:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_member_points_ledger: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_id** | **str**|  | 
 **page_num** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 25]
 **start_date** | **datetime**|  | [optional] 
 **end_date** | **datetime**|  | [optional] 

### Return type

[**WTPointsLedgerPage**](WTPointsLedgerPage.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**404** | Member not found |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_member_redemption_log**
> MSMemberRedemptionPagination fetch_member_redemption_log(pagination_request_with_id_and_without_sort_options)

Get Member redemption log

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.ms_member_redemption_pagination import MSMemberRedemptionPagination
from wallet.models.pagination_request_with_id_and_without_sort_options import PaginationRequestWithIDAndWithoutSortOptions
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    pagination_request_with_id_and_without_sort_options = wallet.PaginationRequestWithIDAndWithoutSortOptions() # PaginationRequestWithIDAndWithoutSortOptions | 

    try:
        # Get Member redemption log
        api_response = api_instance.fetch_member_redemption_log(pagination_request_with_id_and_without_sort_options)
        print("The response of ClubMembersApi->fetch_member_redemption_log:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_member_redemption_log: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagination_request_with_id_and_without_sort_options** | [**PaginationRequestWithIDAndWithoutSortOptions**](PaginationRequestWithIDAndWithoutSortOptions.md)|  | 

### Return type

[**MSMemberRedemptionPagination**](MSMemberRedemptionPagination.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_members_by_page**
> List[WTMember] fetch_members_by_page(pagination_request_with_sort_options)

Get Members

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.pagination_request_with_sort_options import PaginationRequestWithSortOptions
from wallet.models.wt_member import WTMember
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    pagination_request_with_sort_options = wallet.PaginationRequestWithSortOptions() # PaginationRequestWithSortOptions | 

    try:
        # Get Members
        api_response = api_instance.fetch_members_by_page(pagination_request_with_sort_options)
        print("The response of ClubMembersApi->fetch_members_by_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_members_by_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagination_request_with_sort_options** | [**PaginationRequestWithSortOptions**](PaginationRequestWithSortOptions.md)|  | 

### Return type

[**List[WTMember]**](WTMember.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_members_count**
> FetchMembersCount200Response fetch_members_count()

Count Members

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.fetch_members_count200_response import FetchMembersCount200Response
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)

    try:
        # Count Members
        api_response = api_instance.fetch_members_count()
        print("The response of ClubMembersApi->fetch_members_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_members_count: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**FetchMembersCount200Response**](FetchMembersCount200Response.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_points_settings**
> WTPointsSettings fetch_points_settings()

Get points settings

Earning is off until the merchant switches it on. A merchant that never saved settings gets the defaults with `earningEnabled: false`.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_points_settings import WTPointsSettings
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)

    try:
        # Get points settings
        api_response = api_instance.fetch_points_settings()
        print("The response of ClubMembersApi->fetch_points_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->fetch_points_settings: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**WTPointsSettings**](WTPointsSettings.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restore_member**
> WTMember restore_member(id)

Restore Member

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_member import WTMember
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    id = 'id_example' # str | 

    try:
        # Restore Member
        api_response = api_instance.restore_member(id)
        print("The response of ClubMembersApi->restore_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->restore_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**WTMember**](WTMember.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **save_points_settings**
> WTPointsSettings save_points_settings(wt_points_settings_save_params)

Save points settings

Refused with 422 when the merchant's plan doesn't include Points on Purchase.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_points_settings import WTPointsSettings
from wallet.models.wt_points_settings_save_params import WTPointsSettingsSaveParams
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    wt_points_settings_save_params = wallet.WTPointsSettingsSaveParams() # WTPointsSettingsSaveParams | 

    try:
        # Save points settings
        api_response = api_instance.save_points_settings(wt_points_settings_save_params)
        print("The response of ClubMembersApi->save_points_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->save_points_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_points_settings_save_params** | [**WTPointsSettingsSaveParams**](WTPointsSettingsSaveParams.md)|  | 

### Return type

[**WTPointsSettings**](WTPointsSettings.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_members**
> PaginatedWTMembers search_members(member_search)

Search for Members

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.member_search import MemberSearch
from wallet.models.paginated_wt_members import PaginatedWTMembers
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    member_search = wallet.MemberSearch() # MemberSearch | 

    try:
        # Search for Members
        api_response = api_instance.search_members(member_search)
        print("The response of ClubMembersApi->search_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->search_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_search** | [**MemberSearch**](MemberSearch.md)|  | 

### Return type

[**PaginatedWTMembers**](PaginatedWTMembers.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_member**
> WTMember update_member(id, wt_member_update_params)

Update Member

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_member import WTMember
from wallet.models.wt_member_update_params import WTMemberUpdateParams
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_token
configuration.api_key['api_token'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_token'] = 'Bearer'

# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.ClubMembersApi(api_client)
    id = 'id_example' # str | 
    wt_member_update_params = wallet.WTMemberUpdateParams() # WTMemberUpdateParams | 

    try:
        # Update Member
        api_response = api_instance.update_member(id, wt_member_update_params)
        print("The response of ClubMembersApi->update_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClubMembersApi->update_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **wt_member_update_params** | [**WTMemberUpdateParams**](WTMemberUpdateParams.md)|  | 

### Return type

[**WTMember**](WTMember.md)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Authentication Failed |  -  |
**409** | Duplicate Row Found |  -  |
**422** | Validation Failed |  -  |
**424** | Foreign Key does not exist |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

