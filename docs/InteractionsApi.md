# wallet.InteractionsApi

All URIs are relative to *https://api.wall.et*

Method | HTTP request | Description
------------- | ------------- | -------------
[**claim_ticket**](InteractionsApi.md#claim_ticket) | **PUT** /wallet/ticket/claim/{id} | Claim a ticket by ID
[**create_advertisement_credit_scan**](InteractionsApi.md#create_advertisement_credit_scan) | **POST** /wallet/advertisementCredit/scan/{adCreditID} | Create ad credit scan
[**create_employee_v_card**](InteractionsApi.md#create_employee_v_card) | **GET** /wallet/employee/vcard/{id} | Download a representative&#39;s Virtual Business Card
[**create_guest_donation**](InteractionsApi.md#create_guest_donation) | **POST** /wallet/payments/donate | Create a guest tip / donation PaymentIntent (KAN-861)
[**create_guest_payment_intent**](InteractionsApi.md#create_guest_payment_intent) | **POST** /wallet/payments/createIntent | Create a guest checkout PaymentIntent (KAN-802)
[**create_ics_file**](InteractionsApi.md#create_ics_file) | **GET** /wallet/liveevent/ics/{id} | Get ICS for live event
[**create_virtual_business_card_v_card**](InteractionsApi.md#create_virtual_business_card_v_card) | **GET** /wallet/virtualBusinessCard/vCard/{id} | Download a non-representative&#39;s Virtual Business Card
[**fetch_active_dynamic_vouchers**](InteractionsApi.md#fetch_active_dynamic_vouchers) | **GET** /wallet/dyanmicVoucher/fetchActive | Get a merchant&#39;s active dynamic vouchers
[**fetch_advertisement_credit_scans_from_list**](InteractionsApi.md#fetch_advertisement_credit_scans_from_list) | **POST** /wallet/advertisementCredit/fetchScans/{merchantID} | Get multiple credit scans w/ array of IDs
[**fetch_all_static_vouchers_associated_with_customer_with_voucher_id**](InteractionsApi.md#fetch_all_static_vouchers_associated_with_customer_with_voucher_id) | **GET** /wallet/staticVoucher/all | Get a customer&#39;s static vouchers on the basis of a given voucher ID
[**fetch_customer_tickets_with_token**](InteractionsApi.md#fetch_customer_tickets_with_token) | **POST** /wallet/tickets/fetchCustomerTicketsWithToken | Get a customer&#39;s upcoming tickets via phone verification token
[**fetch_dynamic_voucher_with_voucher_id**](InteractionsApi.md#fetch_dynamic_voucher_with_voucher_id) | **GET** /wallet/dynamicVoucher/{voucherID} | Get dynamic voucher
[**fetch_guest_available_credit**](InteractionsApi.md#fetch_guest_available_credit) | **POST** /wallet/payments/availableCredit | The guest&#39;s store credit available at checkout (KAN-1575)
[**fetch_guest_order**](InteractionsApi.md#fetch_guest_order) | **GET** /wallet/payments/order/{id} | Fetch a guest order receipt (KAN-802)
[**fetch_member_information**](InteractionsApi.md#fetch_member_information) | **GET** /wallet/member | Get member information
[**fetch_prize_game_states**](InteractionsApi.md#fetch_prize_game_states) | **GET** /wallet/prizeGame/states | Check the state of prize games a guest&#39;s device remembers Whether each game is upcoming, running or ended, so the wallet home can drop a card for a game the merchant ended early. Takes up to 10 \&quot;PP\&quot; game ids, comma-separated; anything else is ignored. A game that no longer exists reads as \&quot;ended\&quot;. This is a status check: it records no page view.
[**fetch_static_voucher_with_voucher_id**](InteractionsApi.md#fetch_static_voucher_with_voucher_id) | **GET** /wallet/staticVoucher/{voucherID} | Get static voucher
[**fetch_wallet_page_with_token**](InteractionsApi.md#fetch_wallet_page_with_token) | **POST** /wallet/page/token | Get page (token-scoped)
[**fetch_wallet_payment_objects_with_token**](InteractionsApi.md#fetch_wallet_payment_objects_with_token) | **POST** /wallet/paymentObject/token | Get payment objects (token-scoped)
[**find_by_vanity_handle**](InteractionsApi.md#find_by_vanity_handle) | **GET** /wallet/vanityHandle/{handle} | Get vanity handle
[**identify_item**](InteractionsApi.md#identify_item) | **GET** /wallet/item/identify/{itemID} | Identify item
[**play_prize_game**](InteractionsApi.md#play_prize_game) | **POST** /wallet/prizeGame/play | Play a prize game Server-authoritative instant-win play (KAN-307): the server decides win/lose and the prize with a crypto-grade RNG, enforces the per-guest play limit and prize inventory, records the audited play with its odds snapshot, and on a win issues the prize into the guest&#39;s My Prizes via the existing Prize (Advertisement Credit) scan path. Requires the OTP-verified phone token; carries NO payment surface of any kind (plays are always free).
[**price_guest_cart**](InteractionsApi.md#price_guest_cart) | **POST** /wallet/cart/price | Price a guest&#39;s cart
[**release_guest_checkout**](InteractionsApi.md#release_guest_checkout) | **POST** /wallet/payments/releaseCheckout | Close an unpaid guest checkout (KAN-1575)
[**request_merchant_url_redirect**](InteractionsApi.md#request_merchant_url_redirect) | **POST** /wallet/merchantURL/{itemID} | Request Merchant URL
[**subscribe_email**](InteractionsApi.md#subscribe_email) | **POST** /wallet/subscribeEmail | Create email subscriber
[**subscribe_sms**](InteractionsApi.md#subscribe_sms) | **POST** /wallet/subscribeSms | Create sms subscriber


# **claim_ticket**
> Ticket claim_ticket(id, claim_ticket_request)

Claim a ticket by ID

### Example


```python
import wallet
from wallet.models.claim_ticket_request import ClaimTicketRequest
from wallet.models.ticket import Ticket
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
    api_instance = wallet.InteractionsApi(api_client)
    id = 'id_example' # str | 
    claim_ticket_request = wallet.ClaimTicketRequest() # ClaimTicketRequest | 

    try:
        # Claim a ticket by ID
        api_response = api_instance.claim_ticket(id, claim_ticket_request)
        print("The response of InteractionsApi->claim_ticket:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->claim_ticket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **claim_ticket_request** | [**ClaimTicketRequest**](ClaimTicketRequest.md)|  | 

### Return type

[**Ticket**](Ticket.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_advertisement_credit_scan**
> AdvertisementCreditScan create_advertisement_credit_scan(ad_credit_id)

Create ad credit scan

### Example


```python
import wallet
from wallet.models.advertisement_credit_scan import AdvertisementCreditScan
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
    api_instance = wallet.InteractionsApi(api_client)
    ad_credit_id = 'ad_credit_id_example' # str | 

    try:
        # Create ad credit scan
        api_response = api_instance.create_advertisement_credit_scan(ad_credit_id)
        print("The response of InteractionsApi->create_advertisement_credit_scan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->create_advertisement_credit_scan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_credit_id** | **str**|  | 

### Return type

[**AdvertisementCreditScan**](AdvertisementCreditScan.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_employee_v_card**
> object create_employee_v_card(id)

Download a representative's Virtual Business Card

### Example


```python
import wallet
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
    api_instance = wallet.InteractionsApi(api_client)
    id = 'id_example' # str | 

    try:
        # Download a representative's Virtual Business Card
        api_response = api_instance.create_employee_v_card(id)
        print("The response of InteractionsApi->create_employee_v_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->create_employee_v_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**404** | Not Found |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_guest_donation**
> WTGuestCreatePaymentIntentResponse create_guest_donation(wt_guest_donation_request)

Create a guest tip / donation PaymentIntent (KAN-861)

### Example


```python
import wallet
from wallet.models.wt_guest_create_payment_intent_response import WTGuestCreatePaymentIntentResponse
from wallet.models.wt_guest_donation_request import WTGuestDonationRequest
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_guest_donation_request = wallet.WTGuestDonationRequest() # WTGuestDonationRequest | 

    try:
        # Create a guest tip / donation PaymentIntent (KAN-861)
        api_response = api_instance.create_guest_donation(wt_guest_donation_request)
        print("The response of InteractionsApi->create_guest_donation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->create_guest_donation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_guest_donation_request** | [**WTGuestDonationRequest**](WTGuestDonationRequest.md)|  | 

### Return type

[**WTGuestCreatePaymentIntentResponse**](WTGuestCreatePaymentIntentResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_guest_payment_intent**
> WTGuestCreatePaymentIntentResponse create_guest_payment_intent(wt_guest_create_payment_intent_request)

Create a guest checkout PaymentIntent (KAN-802)

### Example


```python
import wallet
from wallet.models.wt_guest_create_payment_intent_request import WTGuestCreatePaymentIntentRequest
from wallet.models.wt_guest_create_payment_intent_response import WTGuestCreatePaymentIntentResponse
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_guest_create_payment_intent_request = wallet.WTGuestCreatePaymentIntentRequest() # WTGuestCreatePaymentIntentRequest | 

    try:
        # Create a guest checkout PaymentIntent (KAN-802)
        api_response = api_instance.create_guest_payment_intent(wt_guest_create_payment_intent_request)
        print("The response of InteractionsApi->create_guest_payment_intent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->create_guest_payment_intent: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_guest_create_payment_intent_request** | [**WTGuestCreatePaymentIntentRequest**](WTGuestCreatePaymentIntentRequest.md)|  | 

### Return type

[**WTGuestCreatePaymentIntentResponse**](WTGuestCreatePaymentIntentResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_ics_file**
> object create_ics_file(id)

Get ICS for live event

### Example


```python
import wallet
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
    api_instance = wallet.InteractionsApi(api_client)
    id = 'id_example' # str | 

    try:
        # Get ICS for live event
        api_response = api_instance.create_ics_file(id)
        print("The response of InteractionsApi->create_ics_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->create_ics_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_virtual_business_card_v_card**
> str create_virtual_business_card_v_card(id)

Download a non-representative's Virtual Business Card

### Example


```python
import wallet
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
    api_instance = wallet.InteractionsApi(api_client)
    id = 'id_example' # str | 

    try:
        # Download a non-representative's Virtual Business Card
        api_response = api_instance.create_virtual_business_card_v_card(id)
        print("The response of InteractionsApi->create_virtual_business_card_v_card:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->create_virtual_business_card_v_card: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**404** | Not Found |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_active_dynamic_vouchers**
> List[DynamicVoucher] fetch_active_dynamic_vouchers(merchant_id)

Get a merchant's active dynamic vouchers

### Example


```python
import wallet
from wallet.models.dynamic_voucher import DynamicVoucher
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
    api_instance = wallet.InteractionsApi(api_client)
    merchant_id = 'merchant_id_example' # str | 

    try:
        # Get a merchant's active dynamic vouchers
        api_response = api_instance.fetch_active_dynamic_vouchers(merchant_id)
        print("The response of InteractionsApi->fetch_active_dynamic_vouchers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_active_dynamic_vouchers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **merchant_id** | **str**|  | 

### Return type

[**List[DynamicVoucher]**](DynamicVoucher.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_advertisement_credit_scans_from_list**
> List[object] fetch_advertisement_credit_scans_from_list(merchant_id, fetch_advertisement_credit_scans_from_list_request)

Get multiple credit scans w/ array of IDs

### Example


```python
import wallet
from wallet.models.fetch_advertisement_credit_scans_from_list_request import FetchAdvertisementCreditScansFromListRequest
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
    api_instance = wallet.InteractionsApi(api_client)
    merchant_id = 'merchant_id_example' # str | 
    fetch_advertisement_credit_scans_from_list_request = wallet.FetchAdvertisementCreditScansFromListRequest() # FetchAdvertisementCreditScansFromListRequest | 

    try:
        # Get multiple credit scans w/ array of IDs
        api_response = api_instance.fetch_advertisement_credit_scans_from_list(merchant_id, fetch_advertisement_credit_scans_from_list_request)
        print("The response of InteractionsApi->fetch_advertisement_credit_scans_from_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_advertisement_credit_scans_from_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **merchant_id** | **str**|  | 
 **fetch_advertisement_credit_scans_from_list_request** | [**FetchAdvertisementCreditScansFromListRequest**](FetchAdvertisementCreditScansFromListRequest.md)|  | 

### Return type

**List[object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_all_static_vouchers_associated_with_customer_with_voucher_id**
> List[FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner] fetch_all_static_vouchers_associated_with_customer_with_voucher_id(voucher_id)

Get a customer's static vouchers on the basis of a given voucher ID

### Example


```python
import wallet
from wallet.models.fetch_all_static_vouchers_associated_with_customer_with_voucher_id200_response_inner import FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner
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
    api_instance = wallet.InteractionsApi(api_client)
    voucher_id = 'voucher_id_example' # str | 

    try:
        # Get a customer's static vouchers on the basis of a given voucher ID
        api_response = api_instance.fetch_all_static_vouchers_associated_with_customer_with_voucher_id(voucher_id)
        print("The response of InteractionsApi->fetch_all_static_vouchers_associated_with_customer_with_voucher_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_all_static_vouchers_associated_with_customer_with_voucher_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **voucher_id** | **str**|  | 

### Return type

[**List[FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner]**](FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_customer_tickets_with_token**
> List[Ticket] fetch_customer_tickets_with_token(fetch_customer_tickets_with_token_request)

Get a customer's upcoming tickets via phone verification token

### Example


```python
import wallet
from wallet.models.fetch_customer_tickets_with_token_request import FetchCustomerTicketsWithTokenRequest
from wallet.models.ticket import Ticket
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
    api_instance = wallet.InteractionsApi(api_client)
    fetch_customer_tickets_with_token_request = wallet.FetchCustomerTicketsWithTokenRequest() # FetchCustomerTicketsWithTokenRequest | 

    try:
        # Get a customer's upcoming tickets via phone verification token
        api_response = api_instance.fetch_customer_tickets_with_token(fetch_customer_tickets_with_token_request)
        print("The response of InteractionsApi->fetch_customer_tickets_with_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_customer_tickets_with_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fetch_customer_tickets_with_token_request** | [**FetchCustomerTicketsWithTokenRequest**](FetchCustomerTicketsWithTokenRequest.md)|  | 

### Return type

[**List[Ticket]**](Ticket.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**401** | Sign-in not recognized |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_dynamic_voucher_with_voucher_id**
> DynamicVoucher fetch_dynamic_voucher_with_voucher_id(voucher_id)

Get dynamic voucher

### Example


```python
import wallet
from wallet.models.dynamic_voucher import DynamicVoucher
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
    api_instance = wallet.InteractionsApi(api_client)
    voucher_id = 'voucher_id_example' # str | 

    try:
        # Get dynamic voucher
        api_response = api_instance.fetch_dynamic_voucher_with_voucher_id(voucher_id)
        print("The response of InteractionsApi->fetch_dynamic_voucher_with_voucher_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_dynamic_voucher_with_voucher_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **voucher_id** | **str**|  | 

### Return type

[**DynamicVoucher**](DynamicVoucher.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_guest_available_credit**
> WTGuestAvailableCredit fetch_guest_available_credit(wt_guest_available_credit_request)

The guest's store credit available at checkout (KAN-1575)

### Example


```python
import wallet
from wallet.models.wt_guest_available_credit import WTGuestAvailableCredit
from wallet.models.wt_guest_available_credit_request import WTGuestAvailableCreditRequest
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_guest_available_credit_request = wallet.WTGuestAvailableCreditRequest() # WTGuestAvailableCreditRequest | 

    try:
        # The guest's store credit available at checkout (KAN-1575)
        api_response = api_instance.fetch_guest_available_credit(wt_guest_available_credit_request)
        print("The response of InteractionsApi->fetch_guest_available_credit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_guest_available_credit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_guest_available_credit_request** | [**WTGuestAvailableCreditRequest**](WTGuestAvailableCreditRequest.md)|  | 

### Return type

[**WTGuestAvailableCredit**](WTGuestAvailableCredit.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_guest_order**
> WTGuestOrderReceipt fetch_guest_order(id, phone_verification_token)

Fetch a guest order receipt (KAN-802)

### Example


```python
import wallet
from wallet.models.wt_guest_order_receipt import WTGuestOrderReceipt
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
    api_instance = wallet.InteractionsApi(api_client)
    id = 'id_example' # str | 
    phone_verification_token = 'phone_verification_token_example' # str | 

    try:
        # Fetch a guest order receipt (KAN-802)
        api_response = api_instance.fetch_guest_order(id, phone_verification_token)
        print("The response of InteractionsApi->fetch_guest_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_guest_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **phone_verification_token** | **str**|  | 

### Return type

[**WTGuestOrderReceipt**](WTGuestOrderReceipt.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_member_information**
> Member fetch_member_information(member_id, merchant_id)

Get member information

### Example

* Api Key Authentication (api_token):

```python
import wallet
from wallet.models.member import Member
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
    api_instance = wallet.InteractionsApi(api_client)
    member_id = 'member_id_example' # str | 
    merchant_id = 'merchant_id_example' # str | 

    try:
        # Get member information
        api_response = api_instance.fetch_member_information(member_id, merchant_id)
        print("The response of InteractionsApi->fetch_member_information:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_member_information: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_id** | **str**|  | 
 **merchant_id** | **str**|  | 

### Return type

[**Member**](Member.md)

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

# **fetch_prize_game_states**
> List[WTPrizeGameStateEntry] fetch_prize_game_states(ids)

Check the state of prize games a guest's device remembers Whether each game is upcoming, running or ended, so the wallet home can drop a card for a game the merchant ended early. Takes up to 10 \"PP\" game ids, comma-separated; anything else is ignored. A game that no longer exists reads as \"ended\". This is a status check: it records no page view.

### Example


```python
import wallet
from wallet.models.wt_prize_game_state_entry import WTPrizeGameStateEntry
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
    api_instance = wallet.InteractionsApi(api_client)
    ids = 'PPa1b2c3d4e5,PPf6g7h8i9j0' # str | Comma-separated \"PP\" game ids, at most 10

    try:
        # Check the state of prize games a guest's device remembers Whether each game is upcoming, running or ended, so the wallet home can drop a card for a game the merchant ended early. Takes up to 10 \"PP\" game ids, comma-separated; anything else is ignored. A game that no longer exists reads as \"ended\". This is a status check: it records no page view.
        api_response = api_instance.fetch_prize_game_states(ids)
        print("The response of InteractionsApi->fetch_prize_game_states:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_prize_game_states: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ids** | **str**| Comma-separated \&quot;PP\&quot; game ids, at most 10 | 

### Return type

[**List[WTPrizeGameStateEntry]**](WTPrizeGameStateEntry.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_static_voucher_with_voucher_id**
> StaticVoucher fetch_static_voucher_with_voucher_id(voucher_id)

Get static voucher

### Example


```python
import wallet
from wallet.models.static_voucher import StaticVoucher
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
    api_instance = wallet.InteractionsApi(api_client)
    voucher_id = 'voucher_id_example' # str | 

    try:
        # Get static voucher
        api_response = api_instance.fetch_static_voucher_with_voucher_id(voucher_id)
        print("The response of InteractionsApi->fetch_static_voucher_with_voucher_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_static_voucher_with_voucher_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **voucher_id** | **str**|  | 

### Return type

[**StaticVoucher**](StaticVoucher.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_wallet_page_with_token**
> object fetch_wallet_page_with_token(wt_fetch_wallet_payment_objects_with_token)

Get page (token-scoped)

### Example


```python
import wallet
from wallet.models.wt_fetch_wallet_payment_objects_with_token import WTFetchWalletPaymentObjectsWithToken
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_fetch_wallet_payment_objects_with_token = wallet.WTFetchWalletPaymentObjectsWithToken() # WTFetchWalletPaymentObjectsWithToken | 

    try:
        # Get page (token-scoped)
        api_response = api_instance.fetch_wallet_page_with_token(wt_fetch_wallet_payment_objects_with_token)
        print("The response of InteractionsApi->fetch_wallet_page_with_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_wallet_page_with_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_fetch_wallet_payment_objects_with_token** | [**WTFetchWalletPaymentObjectsWithToken**](WTFetchWalletPaymentObjectsWithToken.md)|  | 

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
**401** | Sign-in not recognized |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_wallet_payment_objects_with_token**
> object fetch_wallet_payment_objects_with_token(wt_fetch_wallet_payment_objects_with_token)

Get payment objects (token-scoped)

### Example


```python
import wallet
from wallet.models.wt_fetch_wallet_payment_objects_with_token import WTFetchWalletPaymentObjectsWithToken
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_fetch_wallet_payment_objects_with_token = wallet.WTFetchWalletPaymentObjectsWithToken() # WTFetchWalletPaymentObjectsWithToken | 

    try:
        # Get payment objects (token-scoped)
        api_response = api_instance.fetch_wallet_payment_objects_with_token(wt_fetch_wallet_payment_objects_with_token)
        print("The response of InteractionsApi->fetch_wallet_payment_objects_with_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->fetch_wallet_payment_objects_with_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_fetch_wallet_payment_objects_with_token** | [**WTFetchWalletPaymentObjectsWithToken**](WTFetchWalletPaymentObjectsWithToken.md)|  | 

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
**401** | Sign-in not recognized |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **find_by_vanity_handle**
> WalletConfiguration find_by_vanity_handle(handle)

Get vanity handle

### Example


```python
import wallet
from wallet.models.wallet_configuration import WalletConfiguration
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
    api_instance = wallet.InteractionsApi(api_client)
    handle = 'handle_example' # str | 

    try:
        # Get vanity handle
        api_response = api_instance.find_by_vanity_handle(handle)
        print("The response of InteractionsApi->find_by_vanity_handle:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->find_by_vanity_handle: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **str**|  | 

### Return type

[**WalletConfiguration**](WalletConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **identify_item**
> object identify_item(item_id, is_refresh=is_refresh, phone_verification_token=phone_verification_token, referrer=referrer, home_template=home_template)

Identify item

### Example


```python
import wallet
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
    api_instance = wallet.InteractionsApi(api_client)
    item_id = 'item_id_example' # str | 
    is_refresh = True # bool |  (optional)
    phone_verification_token = 'phone_verification_token_example' # str |  (optional)
    referrer = 'referrer_example' # str |  (optional)
    home_template = 'home_template_example' # str | KAN-1353: the admin preview's home layout. Only \"creator\" has an effect (the home read then carries CreatorHome before the merchant saves the template); any other value is ignored. (optional)

    try:
        # Identify item
        api_response = api_instance.identify_item(item_id, is_refresh=is_refresh, phone_verification_token=phone_verification_token, referrer=referrer, home_template=home_template)
        print("The response of InteractionsApi->identify_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->identify_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 
 **is_refresh** | **bool**|  | [optional] 
 **phone_verification_token** | **str**|  | [optional] 
 **referrer** | **str**|  | [optional] 
 **home_template** | **str**| KAN-1353: the admin preview&#39;s home layout. Only \&quot;creator\&quot; has an effect (the home read then carries CreatorHome before the merchant saves the template); any other value is ignored. | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**404** | Not Found |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **play_prize_game**
> WTPrizeGamePlayResult play_prize_game(wt_prize_game_play_request)

Play a prize game Server-authoritative instant-win play (KAN-307): the server decides win/lose and the prize with a crypto-grade RNG, enforces the per-guest play limit and prize inventory, records the audited play with its odds snapshot, and on a win issues the prize into the guest's My Prizes via the existing Prize (Advertisement Credit) scan path. Requires the OTP-verified phone token; carries NO payment surface of any kind (plays are always free).

### Example


```python
import wallet
from wallet.models.wt_prize_game_play_request import WTPrizeGamePlayRequest
from wallet.models.wt_prize_game_play_result import WTPrizeGamePlayResult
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_prize_game_play_request = wallet.WTPrizeGamePlayRequest() # WTPrizeGamePlayRequest | 

    try:
        # Play a prize game Server-authoritative instant-win play (KAN-307): the server decides win/lose and the prize with a crypto-grade RNG, enforces the per-guest play limit and prize inventory, records the audited play with its odds snapshot, and on a win issues the prize into the guest's My Prizes via the existing Prize (Advertisement Credit) scan path. Requires the OTP-verified phone token; carries NO payment surface of any kind (plays are always free).
        api_response = api_instance.play_prize_game(wt_prize_game_play_request)
        print("The response of InteractionsApi->play_prize_game:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->play_prize_game: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_prize_game_play_request** | [**WTPrizeGamePlayRequest**](WTPrizeGamePlayRequest.md)|  | 

### Return type

[**WTPrizeGamePlayResult**](WTPrizeGamePlayResult.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **price_guest_cart**
> WTCartQuote price_guest_cart(wt_cart_price_request)

Price a guest's cart

### Example


```python
import wallet
from wallet.models.wt_cart_price_request import WTCartPriceRequest
from wallet.models.wt_cart_quote import WTCartQuote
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_cart_price_request = wallet.WTCartPriceRequest() # WTCartPriceRequest | 

    try:
        # Price a guest's cart
        api_response = api_instance.price_guest_cart(wt_cart_price_request)
        print("The response of InteractionsApi->price_guest_cart:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->price_guest_cart: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_cart_price_request** | [**WTCartPriceRequest**](WTCartPriceRequest.md)|  | 

### Return type

[**WTCartQuote**](WTCartQuote.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **release_guest_checkout**
> WTGuestReleaseCheckout release_guest_checkout(wt_guest_release_checkout_request)

Close an unpaid guest checkout (KAN-1575)

### Example


```python
import wallet
from wallet.models.wt_guest_release_checkout import WTGuestReleaseCheckout
from wallet.models.wt_guest_release_checkout_request import WTGuestReleaseCheckoutRequest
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_guest_release_checkout_request = wallet.WTGuestReleaseCheckoutRequest() # WTGuestReleaseCheckoutRequest | 

    try:
        # Close an unpaid guest checkout (KAN-1575)
        api_response = api_instance.release_guest_checkout(wt_guest_release_checkout_request)
        print("The response of InteractionsApi->release_guest_checkout:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->release_guest_checkout: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_guest_release_checkout_request** | [**WTGuestReleaseCheckoutRequest**](WTGuestReleaseCheckoutRequest.md)|  | 

### Return type

[**WTGuestReleaseCheckout**](WTGuestReleaseCheckout.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **request_merchant_url_redirect**
> object request_merchant_url_redirect(item_id, browser_details)

Request Merchant URL

### Example


```python
import wallet
from wallet.models.browser_details import BrowserDetails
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
    api_instance = wallet.InteractionsApi(api_client)
    item_id = 'item_id_example' # str | 
    browser_details = wallet.BrowserDetails() # BrowserDetails | 

    try:
        # Request Merchant URL
        api_response = api_instance.request_merchant_url_redirect(item_id, browser_details)
        print("The response of InteractionsApi->request_merchant_url_redirect:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->request_merchant_url_redirect: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 
 **browser_details** | [**BrowserDetails**](BrowserDetails.md)|  | 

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
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **subscribe_email**
> EmailSubscriber subscribe_email(wt_email_subscriber_create_params_wallet_ui)

Create email subscriber

### Example


```python
import wallet
from wallet.models.email_subscriber import EmailSubscriber
from wallet.models.wt_email_subscriber_create_params_wallet_ui import WTEmailSubscriberCreateParamsWalletUI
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_email_subscriber_create_params_wallet_ui = wallet.WTEmailSubscriberCreateParamsWalletUI() # WTEmailSubscriberCreateParamsWalletUI | 

    try:
        # Create email subscriber
        api_response = api_instance.subscribe_email(wt_email_subscriber_create_params_wallet_ui)
        print("The response of InteractionsApi->subscribe_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->subscribe_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_email_subscriber_create_params_wallet_ui** | [**WTEmailSubscriberCreateParamsWalletUI**](WTEmailSubscriberCreateParamsWalletUI.md)|  | 

### Return type

[**EmailSubscriber**](EmailSubscriber.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **subscribe_sms**
> SmsSubscriber subscribe_sms(wt_sms_subscriber_create_params_wallet_ui)

Create sms subscriber

### Example


```python
import wallet
from wallet.models.sms_subscriber import SmsSubscriber
from wallet.models.wt_sms_subscriber_create_params_wallet_ui import WTSmsSubscriberCreateParamsWalletUI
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
    api_instance = wallet.InteractionsApi(api_client)
    wt_sms_subscriber_create_params_wallet_ui = wallet.WTSmsSubscriberCreateParamsWalletUI() # WTSmsSubscriberCreateParamsWalletUI | 

    try:
        # Create sms subscriber
        api_response = api_instance.subscribe_sms(wt_sms_subscriber_create_params_wallet_ui)
        print("The response of InteractionsApi->subscribe_sms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InteractionsApi->subscribe_sms: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wt_sms_subscriber_create_params_wallet_ui** | [**WTSmsSubscriberCreateParamsWalletUI**](WTSmsSubscriberCreateParamsWalletUI.md)|  | 

### Return type

[**SmsSubscriber**](SmsSubscriber.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**422** | Validation Failed |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

