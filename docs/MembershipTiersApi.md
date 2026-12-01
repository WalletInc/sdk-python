# wallet.MembershipTiersApi

All URIs are relative to *https://api.wall.et*

Method | HTTP request | Description
------------- | ------------- | -------------
[**archive_membership_tier**](MembershipTiersApi.md#archive_membership_tier) | **DELETE** /v2/membership/tier/{id} | Archive Membership Tier
[**create_membership_tier**](MembershipTiersApi.md#create_membership_tier) | **POST** /v2/membership/tier | Create Membership Tier
[**fetch_all_membership_tiers**](MembershipTiersApi.md#fetch_all_membership_tiers) | **GET** /v2/membership/tier/all | Get all Membership Tiers
[**fetch_all_membership_tiers_with_member_count**](MembershipTiersApi.md#fetch_all_membership_tiers_with_member_count) | **GET** /v2/membership/tier/allWithMemberCount | Get all Membership Tiers with member count
[**fetch_membership_tier_by_id**](MembershipTiersApi.md#fetch_membership_tier_by_id) | **GET** /v2/membership/tier/{id} | Get Membership Tier
[**fetch_membership_tier_history_log**](MembershipTiersApi.md#fetch_membership_tier_history_log) | **POST** /v2/membership/tier/history/log | Get Membership Tier history
[**fetch_membership_tier_redemption_log**](MembershipTiersApi.md#fetch_membership_tier_redemption_log) | **POST** /v2/membership/tier/redemption/log | Get Membership Tier redemption log
[**fetch_tier_threshold_versions**](MembershipTiersApi.md#fetch_tier_threshold_versions) | **GET** /membership/tier/{tierID}/threshold/versions | List a tier&#39;s threshold versions
[**preview_tier_threshold**](MembershipTiersApi.md#preview_tier_threshold) | **POST** /membership/tier/{tierID}/threshold/preview | Preview a tier threshold
[**restore_membership_tier**](MembershipTiersApi.md#restore_membership_tier) | **PATCH** /v2/membership/tier/{id} | Restore Membership Tier
[**save_tier_threshold**](MembershipTiersApi.md#save_tier_threshold) | **POST** /membership/tier/{tierID}/threshold | Save a tier threshold
[**undo_tier_threshold**](MembershipTiersApi.md#undo_tier_threshold) | **POST** /membership/tier/threshold/version/{versionID}/undo | Undo a tier threshold change
[**update_membership_tier**](MembershipTiersApi.md#update_membership_tier) | **PUT** /v2/membership/tier/{id} | Update Membership Tier


# **archive_membership_tier**
> WTMembershipTier archive_membership_tier(id)

Archive Membership Tier

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier import WTMembershipTier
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
    api_instance = wallet.MembershipTiersApi(api_client)
    id = 'id_example' # str | 

    try:
        # Archive Membership Tier
        api_response = api_instance.archive_membership_tier(id)
        print("The response of MembershipTiersApi->archive_membership_tier:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->archive_membership_tier: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**WTMembershipTier**](WTMembershipTier.md)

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

# **create_membership_tier**
> WTMembershipTier create_membership_tier(wt_membership_tier_creation_params)

Create Membership Tier

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier import WTMembershipTier
from wallet.models.wt_membership_tier_creation_params import WTMembershipTierCreationParams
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
    api_instance = wallet.MembershipTiersApi(api_client)
    wt_membership_tier_creation_params = wallet.WTMembershipTierCreationParams() # WTMembershipTierCreationParams | 

    try:
        # Create Membership Tier
        api_response = api_instance.create_membership_tier(wt_membership_tier_creation_params)
        print("The response of MembershipTiersApi->create_membership_tier:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->create_membership_tier: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_membership_tier_creation_params** | [**WTMembershipTierCreationParams**](WTMembershipTierCreationParams.md)|  | 

### Return type

[**WTMembershipTier**](WTMembershipTier.md)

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

# **fetch_all_membership_tiers**
> List[WTMembershipTier] fetch_all_membership_tiers(is_archive_included=is_archive_included)

Get all Membership Tiers

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier import WTMembershipTier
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
    api_instance = wallet.MembershipTiersApi(api_client)
    is_archive_included = True # bool |  (optional)

    try:
        # Get all Membership Tiers
        api_response = api_instance.fetch_all_membership_tiers(is_archive_included=is_archive_included)
        print("The response of MembershipTiersApi->fetch_all_membership_tiers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->fetch_all_membership_tiers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **is_archive_included** | **bool**|  | [optional] 

### Return type

[**List[WTMembershipTier]**](WTMembershipTier.md)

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

# **fetch_all_membership_tiers_with_member_count**
> List[WTMembershipTierWithMemberCount] fetch_all_membership_tiers_with_member_count(is_archive_included=is_archive_included)

Get all Membership Tiers with member count

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier_with_member_count import WTMembershipTierWithMemberCount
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
    api_instance = wallet.MembershipTiersApi(api_client)
    is_archive_included = True # bool |  (optional)

    try:
        # Get all Membership Tiers with member count
        api_response = api_instance.fetch_all_membership_tiers_with_member_count(is_archive_included=is_archive_included)
        print("The response of MembershipTiersApi->fetch_all_membership_tiers_with_member_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->fetch_all_membership_tiers_with_member_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **is_archive_included** | **bool**|  | [optional] 

### Return type

[**List[WTMembershipTierWithMemberCount]**](WTMembershipTierWithMemberCount.md)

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

# **fetch_membership_tier_by_id**
> WTMembershipTier fetch_membership_tier_by_id(id)

Get Membership Tier

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier import WTMembershipTier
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
    api_instance = wallet.MembershipTiersApi(api_client)
    id = 'id_example' # str | 

    try:
        # Get Membership Tier
        api_response = api_instance.fetch_membership_tier_by_id(id)
        print("The response of MembershipTiersApi->fetch_membership_tier_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->fetch_membership_tier_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**WTMembershipTier**](WTMembershipTier.md)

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

# **fetch_membership_tier_history_log**
> MSMembershipTierHistoryPagination fetch_membership_tier_history_log(pagination_request_with_id_and_without_sort_options)

Get Membership Tier history

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.ms_membership_tier_history_pagination import MSMembershipTierHistoryPagination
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
    api_instance = wallet.MembershipTiersApi(api_client)
    pagination_request_with_id_and_without_sort_options = wallet.PaginationRequestWithIDAndWithoutSortOptions() # PaginationRequestWithIDAndWithoutSortOptions | 

    try:
        # Get Membership Tier history
        api_response = api_instance.fetch_membership_tier_history_log(pagination_request_with_id_and_without_sort_options)
        print("The response of MembershipTiersApi->fetch_membership_tier_history_log:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->fetch_membership_tier_history_log: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagination_request_with_id_and_without_sort_options** | [**PaginationRequestWithIDAndWithoutSortOptions**](PaginationRequestWithIDAndWithoutSortOptions.md)|  | 

### Return type

[**MSMembershipTierHistoryPagination**](MSMembershipTierHistoryPagination.md)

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

# **fetch_membership_tier_redemption_log**
> MSMembershipTierRedemptionPagination fetch_membership_tier_redemption_log(pagination_request_with_id_and_without_sort_options)

Get Membership Tier redemption log

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.ms_membership_tier_redemption_pagination import MSMembershipTierRedemptionPagination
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
    api_instance = wallet.MembershipTiersApi(api_client)
    pagination_request_with_id_and_without_sort_options = wallet.PaginationRequestWithIDAndWithoutSortOptions() # PaginationRequestWithIDAndWithoutSortOptions | 

    try:
        # Get Membership Tier redemption log
        api_response = api_instance.fetch_membership_tier_redemption_log(pagination_request_with_id_and_without_sort_options)
        print("The response of MembershipTiersApi->fetch_membership_tier_redemption_log:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->fetch_membership_tier_redemption_log: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pagination_request_with_id_and_without_sort_options** | [**PaginationRequestWithIDAndWithoutSortOptions**](PaginationRequestWithIDAndWithoutSortOptions.md)|  | 

### Return type

[**MSMembershipTierRedemptionPagination**](MSMembershipTierRedemptionPagination.md)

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

# **fetch_tier_threshold_versions**
> List[WTTierThresholdVersion] fetch_tier_threshold_versions(tier_id)

List a tier's threshold versions

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_tier_threshold_version import WTTierThresholdVersion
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
    api_instance = wallet.MembershipTiersApi(api_client)
    tier_id = 'tier_id_example' # str | 

    try:
        # List a tier's threshold versions
        api_response = api_instance.fetch_tier_threshold_versions(tier_id)
        print("The response of MembershipTiersApi->fetch_tier_threshold_versions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->fetch_tier_threshold_versions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tier_id** | **str**|  | 

### Return type

[**List[WTTierThresholdVersion]**](WTTierThresholdVersion.md)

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

# **preview_tier_threshold**
> WTTierThresholdPreview preview_tier_threshold(tier_id, wt_tier_threshold_params)

Preview a tier threshold

Shows how many members would move up to this tier if `qualifyPoints` were saved. Changes nothing. 409 when another live tier already uses that threshold; 422 on a manual-only tier.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_tier_threshold_params import WTTierThresholdParams
from wallet.models.wt_tier_threshold_preview import WTTierThresholdPreview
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
    api_instance = wallet.MembershipTiersApi(api_client)
    tier_id = 'tier_id_example' # str | 
    wt_tier_threshold_params = wallet.WTTierThresholdParams() # WTTierThresholdParams | 

    try:
        # Preview a tier threshold
        api_response = api_instance.preview_tier_threshold(tier_id, wt_tier_threshold_params)
        print("The response of MembershipTiersApi->preview_tier_threshold:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->preview_tier_threshold: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tier_id** | **str**|  | 
 **wt_tier_threshold_params** | [**WTTierThresholdParams**](WTTierThresholdParams.md)|  | 

### Return type

[**WTTierThresholdPreview**](WTTierThresholdPreview.md)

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
**409** | Another tier uses this threshold |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restore_membership_tier**
> WTMembershipTier restore_membership_tier(id)

Restore Membership Tier

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier import WTMembershipTier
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
    api_instance = wallet.MembershipTiersApi(api_client)
    id = 'id_example' # str | 

    try:
        # Restore Membership Tier
        api_response = api_instance.restore_membership_tier(id)
        print("The response of MembershipTiersApi->restore_membership_tier:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->restore_membership_tier: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**WTMembershipTier**](WTMembershipTier.md)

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

# **save_tier_threshold**
> WTTierThresholdApplyResult save_tier_threshold(tier_id, wt_tier_threshold_params)

Save a tier threshold

Saves the threshold as a new version and moves qualifying members up at once. Undo it with the version id returned.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_tier_threshold_apply_result import WTTierThresholdApplyResult
from wallet.models.wt_tier_threshold_params import WTTierThresholdParams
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
    api_instance = wallet.MembershipTiersApi(api_client)
    tier_id = 'tier_id_example' # str | 
    wt_tier_threshold_params = wallet.WTTierThresholdParams() # WTTierThresholdParams | 

    try:
        # Save a tier threshold
        api_response = api_instance.save_tier_threshold(tier_id, wt_tier_threshold_params)
        print("The response of MembershipTiersApi->save_tier_threshold:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->save_tier_threshold: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tier_id** | **str**|  | 
 **wt_tier_threshold_params** | [**WTTierThresholdParams**](WTTierThresholdParams.md)|  | 

### Return type

[**WTTierThresholdApplyResult**](WTTierThresholdApplyResult.md)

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
**409** | Another tier uses this threshold |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **undo_tier_threshold**
> WTTierThresholdUndoResult undo_tier_threshold(version_id, wt_tier_threshold_undo_params)

Undo a tier threshold change

Moves back the members that version moved and restores the previous threshold, written as a new version. Only the tier's current version can be undone (409 otherwise). Send `dryRun: true` first to get the counts without changing anything.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_tier_threshold_undo_params import WTTierThresholdUndoParams
from wallet.models.wt_tier_threshold_undo_result import WTTierThresholdUndoResult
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
    api_instance = wallet.MembershipTiersApi(api_client)
    version_id = 'version_id_example' # str | 
    wt_tier_threshold_undo_params = wallet.WTTierThresholdUndoParams() # WTTierThresholdUndoParams | 

    try:
        # Undo a tier threshold change
        api_response = api_instance.undo_tier_threshold(version_id, wt_tier_threshold_undo_params)
        print("The response of MembershipTiersApi->undo_tier_threshold:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->undo_tier_threshold: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **version_id** | **str**|  | 
 **wt_tier_threshold_undo_params** | [**WTTierThresholdUndoParams**](WTTierThresholdUndoParams.md)|  | 

### Return type

[**WTTierThresholdUndoResult**](WTTierThresholdUndoResult.md)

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
**409** | Not the current version |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_membership_tier**
> WTMembershipTier update_membership_tier(id, wt_membership_tier_update_params)

Update Membership Tier

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_membership_tier import WTMembershipTier
from wallet.models.wt_membership_tier_update_params import WTMembershipTierUpdateParams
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
    api_instance = wallet.MembershipTiersApi(api_client)
    id = 'id_example' # str | 
    wt_membership_tier_update_params = wallet.WTMembershipTierUpdateParams() # WTMembershipTierUpdateParams | 

    try:
        # Update Membership Tier
        api_response = api_instance.update_membership_tier(id, wt_membership_tier_update_params)
        print("The response of MembershipTiersApi->update_membership_tier:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembershipTiersApi->update_membership_tier: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **wt_membership_tier_update_params** | [**WTMembershipTierUpdateParams**](WTMembershipTierUpdateParams.md)|  | 

### Return type

[**WTMembershipTier**](WTMembershipTier.md)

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

