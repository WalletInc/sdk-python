# wallet.WalletWebTerminalApi

All URIs are relative to *https://api.wall.et*

Method | HTTP request | Description
------------- | ------------- | -------------
[**award_points_from_web_terminal**](WalletWebTerminalApi.md#award_points_from_web_terminal) | **POST** /pos/web/member/{memberID}/points/award | Award points
[**fetch_wallet_item_from_web_terminal**](WalletWebTerminalApi.md#fetch_wallet_item_from_web_terminal) | **GET** /v2/pos/web/item/{itemID} | Get item
[**redeem_wallet_item_from_web_terminal**](WalletWebTerminalApi.md#redeem_wallet_item_from_web_terminal) | **POST** /v2/pos/web/item/redeem/{itemID} | Redeem item
[**refund_wallet_item_from_web_terminal**](WalletWebTerminalApi.md#refund_wallet_item_from_web_terminal) | **POST** /v2/pos/web/item/refund/{ledgerEntryID} | Refund transaction
[**undo_points_award_from_web_terminal**](WalletWebTerminalApi.md#undo_points_award_from_web_terminal) | **POST** /pos/web/member/{memberID}/points/award/{idempotencyKey}/undo | Undo an award


# **award_points_from_web_terminal**
> WTPointsAwardResult award_points_from_web_terminal(member_id, wt_points_award_params)

Award points

Awards points for the amount the guest paid. When the merchant has earning switched off, nothing is awarded and the answer is `{skipped: \"earning_off\"}`. A check over the merchant's per-check limit is refused with 422. Sending the same `idempotencyKey` again returns the original award.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_points_award_params import WTPointsAwardParams
from wallet.models.wt_points_award_result import WTPointsAwardResult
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
    api_instance = wallet.WalletWebTerminalApi(api_client)
    member_id = 'member_id_example' # str | 
    wt_points_award_params = wallet.WTPointsAwardParams() # WTPointsAwardParams | 

    try:
        # Award points
        api_response = api_instance.award_points_from_web_terminal(member_id, wt_points_award_params)
        print("The response of WalletWebTerminalApi->award_points_from_web_terminal:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WalletWebTerminalApi->award_points_from_web_terminal: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_id** | **str**|  | 
 **wt_points_award_params** | [**WTPointsAwardParams**](WTPointsAwardParams.md)|  | 

### Return type

[**WTPointsAwardResult**](WTPointsAwardResult.md)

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

# **fetch_wallet_item_from_web_terminal**
> object fetch_wallet_item_from_web_terminal(item_id)

Get item

### Example

* Api Key Authentication (api_token):

```python
import wallet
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
    api_instance = wallet.WalletWebTerminalApi(api_client)
    item_id = 'item_id_example' # str | 

    try:
        # Get item
        api_response = api_instance.fetch_wallet_item_from_web_terminal(item_id)
        print("The response of WalletWebTerminalApi->fetch_wallet_item_from_web_terminal:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WalletWebTerminalApi->fetch_wallet_item_from_web_terminal: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 

### Return type

**object**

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

# **redeem_wallet_item_from_web_terminal**
> object redeem_wallet_item_from_web_terminal(item_id, wt_wallet_item_redemption)

Redeem item

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_wallet_item_redemption import WTWalletItemRedemption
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
    api_instance = wallet.WalletWebTerminalApi(api_client)
    item_id = 'item_id_example' # str | 
    wt_wallet_item_redemption = wallet.WTWalletItemRedemption() # WTWalletItemRedemption | 

    try:
        # Redeem item
        api_response = api_instance.redeem_wallet_item_from_web_terminal(item_id, wt_wallet_item_redemption)
        print("The response of WalletWebTerminalApi->redeem_wallet_item_from_web_terminal:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WalletWebTerminalApi->redeem_wallet_item_from_web_terminal: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 
 **wt_wallet_item_redemption** | [**WTWalletItemRedemption**](WTWalletItemRedemption.md)|  | 

### Return type

**object**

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

# **refund_wallet_item_from_web_terminal**
> object refund_wallet_item_from_web_terminal(ledger_entry_id)

Refund transaction

### Example

* Api Key Authentication (api_token):

```python
import wallet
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
    api_instance = wallet.WalletWebTerminalApi(api_client)
    ledger_entry_id = 'ledger_entry_id_example' # str | 

    try:
        # Refund transaction
        api_response = api_instance.refund_wallet_item_from_web_terminal(ledger_entry_id)
        print("The response of WalletWebTerminalApi->refund_wallet_item_from_web_terminal:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WalletWebTerminalApi->refund_wallet_item_from_web_terminal: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ledger_entry_id** | **str**|  | 

### Return type

**object**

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

# **undo_points_award_from_web_terminal**
> WTPointsAwardUndoResult undo_points_award_from_web_terminal(member_id, idempotency_key)

Undo an award

Takes back what's left of an award. If the award moved the member up a tier and nothing has moved them since, the upgrade is taken back too. 422 when nothing is left to reverse.

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_points_award_undo_result import WTPointsAwardUndoResult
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
    api_instance = wallet.WalletWebTerminalApi(api_client)
    member_id = 'member_id_example' # str | 
    idempotency_key = 'idempotency_key_example' # str | 

    try:
        # Undo an award
        api_response = api_instance.undo_points_award_from_web_terminal(member_id, idempotency_key)
        print("The response of WalletWebTerminalApi->undo_points_award_from_web_terminal:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WalletWebTerminalApi->undo_points_award_from_web_terminal: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_id** | **str**|  | 
 **idempotency_key** | **str**|  | 

### Return type

[**WTPointsAwardUndoResult**](WTPointsAwardUndoResult.md)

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

