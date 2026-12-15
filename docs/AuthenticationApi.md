# wallet.AuthenticationApi

All URIs are relative to *https://api.wall.et*

Method | HTTP request | Description
------------- | ------------- | -------------
[**login**](AuthenticationApi.md#login) | **POST** /authentication/login | Login
[**login_second_factor**](AuthenticationApi.md#login_second_factor) | **POST** /authentication/login/mfa | Login, second step (two-factor)
[**login_status**](AuthenticationApi.md#login_status) | **GET** /authentication/status/{token} | Retrieve session token status
[**register**](AuthenticationApi.md#register) | **POST** /authentication/register | Register
[**two_factor_confirm**](AuthenticationApi.md#two_factor_confirm) | **POST** /authentication/mfa/confirm | Confirm two-factor setup
[**two_factor_disable**](AuthenticationApi.md#two_factor_disable) | **POST** /authentication/mfa/disable | Turn two-factor sign-in off
[**two_factor_replace_recovery_codes**](AuthenticationApi.md#two_factor_replace_recovery_codes) | **POST** /authentication/mfa/recoveryCodes | Replace recovery codes
[**two_factor_setup**](AuthenticationApi.md#two_factor_setup) | **POST** /authentication/mfa/setup | Start two-factor setup
[**two_factor_status**](AuthenticationApi.md#two_factor_status) | **GET** /authentication/mfa | Two-factor sign-in status


# **login**
> WTAuthenticationLoginResponse login(wt_authentication_login_request)

Login

### Example


```python
import wallet
from wallet.models.wt_authentication_login_request import WTAuthenticationLoginRequest
from wallet.models.wt_authentication_login_response import WTAuthenticationLoginResponse
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)


# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.AuthenticationApi(api_client)
    wt_authentication_login_request = wallet.WTAuthenticationLoginRequest() # WTAuthenticationLoginRequest | 

    try:
        # Login
        api_response = api_instance.login(wt_authentication_login_request)
        print("The response of AuthenticationApi->login:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->login: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_authentication_login_request** | [**WTAuthenticationLoginRequest**](WTAuthenticationLoginRequest.md)|  | 

### Return type

[**WTAuthenticationLoginResponse**](WTAuthenticationLoginResponse.md)

### Authorization

No authorization required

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

# **login_second_factor**
> object login_second_factor(wt_authentication_login_second_factor_request)

Login, second step (two-factor)

### Example


```python
import wallet
from wallet.models.wt_authentication_login_second_factor_request import WTAuthenticationLoginSecondFactorRequest
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)


# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.AuthenticationApi(api_client)
    wt_authentication_login_second_factor_request = wallet.WTAuthenticationLoginSecondFactorRequest() # WTAuthenticationLoginSecondFactorRequest | 

    try:
        # Login, second step (two-factor)
        api_response = api_instance.login_second_factor(wt_authentication_login_second_factor_request)
        print("The response of AuthenticationApi->login_second_factor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->login_second_factor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_authentication_login_second_factor_request** | [**WTAuthenticationLoginSecondFactorRequest**](WTAuthenticationLoginSecondFactorRequest.md)|  | 

### Return type

**object**

### Authorization

No authorization required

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

# **login_status**
> LoginStatus200Response login_status(token)

Retrieve session token status

### Example


```python
import wallet
from wallet.models.login_status200_response import LoginStatus200Response
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)


# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.AuthenticationApi(api_client)
    token = 'token_example' # str | 

    try:
        # Retrieve session token status
        api_response = api_instance.login_status(token)
        print("The response of AuthenticationApi->login_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->login_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**|  | 

### Return type

[**LoginStatus200Response**](LoginStatus200Response.md)

### Authorization

No authorization required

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

# **register**
> Employee register(wt_authentication_register)

Register

### Example


```python
import wallet
from wallet.models.employee import Employee
from wallet.models.wt_authentication_register import WTAuthenticationRegister
from wallet.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wall.et
# See configuration.py for a list of all supported configuration parameters.
configuration = wallet.Configuration(
    host = "https://api.wall.et"
)


# Enter a context with an instance of the API client
with wallet.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wallet.AuthenticationApi(api_client)
    wt_authentication_register = wallet.WTAuthenticationRegister() # WTAuthenticationRegister | 

    try:
        # Register
        api_response = api_instance.register(wt_authentication_register)
        print("The response of AuthenticationApi->register:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->register: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_authentication_register** | [**WTAuthenticationRegister**](WTAuthenticationRegister.md)|  | 

### Return type

[**Employee**](Employee.md)

### Authorization

No authorization required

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

# **two_factor_confirm**
> WTTwoFactorRecoveryCodes two_factor_confirm(wt_two_factor_code)

Confirm two-factor setup

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_two_factor_code import WTTwoFactorCode
from wallet.models.wt_two_factor_recovery_codes import WTTwoFactorRecoveryCodes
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
    api_instance = wallet.AuthenticationApi(api_client)
    wt_two_factor_code = wallet.WTTwoFactorCode() # WTTwoFactorCode | 

    try:
        # Confirm two-factor setup
        api_response = api_instance.two_factor_confirm(wt_two_factor_code)
        print("The response of AuthenticationApi->two_factor_confirm:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->two_factor_confirm: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_two_factor_code** | [**WTTwoFactorCode**](WTTwoFactorCode.md)|  | 

### Return type

[**WTTwoFactorRecoveryCodes**](WTTwoFactorRecoveryCodes.md)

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

# **two_factor_disable**
> two_factor_disable(wt_two_factor_disable)

Turn two-factor sign-in off

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_two_factor_disable import WTTwoFactorDisable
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
    api_instance = wallet.AuthenticationApi(api_client)
    wt_two_factor_disable = wallet.WTTwoFactorDisable() # WTTwoFactorDisable | 

    try:
        # Turn two-factor sign-in off
        api_instance.two_factor_disable(wt_two_factor_disable)
    except Exception as e:
        print("Exception when calling AuthenticationApi->two_factor_disable: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_two_factor_disable** | [**WTTwoFactorDisable**](WTTwoFactorDisable.md)|  | 

### Return type

void (empty response body)

### Authorization

[api_token](../README.md#api_token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Turned off |  -  |
**401** | Authentication Failed |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **two_factor_replace_recovery_codes**
> WTTwoFactorRecoveryCodes two_factor_replace_recovery_codes(wt_two_factor_code)

Replace recovery codes

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_two_factor_code import WTTwoFactorCode
from wallet.models.wt_two_factor_recovery_codes import WTTwoFactorRecoveryCodes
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
    api_instance = wallet.AuthenticationApi(api_client)
    wt_two_factor_code = wallet.WTTwoFactorCode() # WTTwoFactorCode | 

    try:
        # Replace recovery codes
        api_response = api_instance.two_factor_replace_recovery_codes(wt_two_factor_code)
        print("The response of AuthenticationApi->two_factor_replace_recovery_codes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->two_factor_replace_recovery_codes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_two_factor_code** | [**WTTwoFactorCode**](WTTwoFactorCode.md)|  | 

### Return type

[**WTTwoFactorRecoveryCodes**](WTTwoFactorRecoveryCodes.md)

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

# **two_factor_setup**
> WTTwoFactorSetup two_factor_setup(wt_two_factor_setup_request=wt_two_factor_setup_request)

Start two-factor setup

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_two_factor_setup import WTTwoFactorSetup
from wallet.models.wt_two_factor_setup_request import WTTwoFactorSetupRequest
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
    api_instance = wallet.AuthenticationApi(api_client)
    wt_two_factor_setup_request = wallet.WTTwoFactorSetupRequest() # WTTwoFactorSetupRequest |  (optional)

    try:
        # Start two-factor setup
        api_response = api_instance.two_factor_setup(wt_two_factor_setup_request=wt_two_factor_setup_request)
        print("The response of AuthenticationApi->two_factor_setup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->two_factor_setup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_two_factor_setup_request** | [**WTTwoFactorSetupRequest**](WTTwoFactorSetupRequest.md)|  | [optional] 

### Return type

[**WTTwoFactorSetup**](WTTwoFactorSetup.md)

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

# **two_factor_status**
> WTTwoFactorStatus two_factor_status()

Two-factor sign-in status

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.wt_two_factor_status import WTTwoFactorStatus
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
    api_instance = wallet.AuthenticationApi(api_client)

    try:
        # Two-factor sign-in status
        api_response = api_instance.two_factor_status()
        print("The response of AuthenticationApi->two_factor_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->two_factor_status: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**WTTwoFactorStatus**](WTTwoFactorStatus.md)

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

