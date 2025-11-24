# ionoscloud_logging.CentralApi

All URIs are relative to *https://logging.de-fra.ionos.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**central_find_by_id**](CentralApi.md#central_find_by_id) | **GET** /central/{centralId} | Retrieve CentralLogging
[**central_get**](CentralApi.md#central_get) | **GET** /central | Retrieve all CentralLogging
[**central_put**](CentralApi.md#central_put) | **PUT** /central/{centralId} | Ensure CentralLogging


# **central_find_by_id**
> CentralLoggingRead central_find_by_id(central_id)

Retrieve CentralLogging

Returns the CentralLogging by ID.

### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.central_logging_read import CentralLoggingRead
from ionoscloud_logging.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://logging.de-fra.ionos.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ionoscloud_logging.Configuration(
    host = "https://logging.de-fra.ionos.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): tokenAuth
configuration = ionoscloud_logging.Configuration(
    token = os.environ["IONOS_TOKEN"]
)

# Enter a context with an instance of the API client
with ionoscloud_logging.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ionoscloud_logging.CentralApi(api_client)
    central_id = '40740a56-ee77-5bff-8abc-2dda26b3144f' # str | The ID (UUID) of the CentralLogging.

    try:
        # Retrieve CentralLogging
        api_response = api_instance.central_find_by_id(central_id)
        print("The response of CentralApi->central_find_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CentralApi->central_find_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **central_id** | **str**| The ID (UUID) of the CentralLogging. | 

### Return type

[**CentralLoggingRead**](CentralLoggingRead.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Getting CentralLogging was successful. |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**404** | ### Not Found The resource that was requested could not be found.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **central_get**
> CentralLoggingReadList central_get()

Retrieve all CentralLogging

This endpoint enables retrieving all CentralLogging using
pagination and optional filters.


### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.central_logging_read_list import CentralLoggingReadList
from ionoscloud_logging.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://logging.de-fra.ionos.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ionoscloud_logging.Configuration(
    host = "https://logging.de-fra.ionos.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): tokenAuth
configuration = ionoscloud_logging.Configuration(
    token = os.environ["IONOS_TOKEN"]
)

# Enter a context with an instance of the API client
with ionoscloud_logging.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ionoscloud_logging.CentralApi(api_client)

    try:
        # Retrieve all CentralLogging
        api_response = api_instance.central_get()
        print("The response of CentralApi->central_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CentralApi->central_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**CentralLoggingReadList**](CentralLoggingReadList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returned all requested CentralLogging successfully.  |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **central_put**
> CentralLoggingRead central_put(central_id, central_logging_ensure)

Ensure CentralLogging

Ensures that the CentralLogging with the provided ID is created or modified.
The full CentralLogging needs to be provided to ensure
(either update or create) the CentralLogging. Non present data will
only be filled with defaults or left empty, but not take
previous values into consideration.


### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.central_logging_ensure import CentralLoggingEnsure
from ionoscloud_logging.models.central_logging_read import CentralLoggingRead
from ionoscloud_logging.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://logging.de-fra.ionos.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ionoscloud_logging.Configuration(
    host = "https://logging.de-fra.ionos.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): tokenAuth
configuration = ionoscloud_logging.Configuration(
    token = os.environ["IONOS_TOKEN"]
)

# Enter a context with an instance of the API client
with ionoscloud_logging.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ionoscloud_logging.CentralApi(api_client)
    central_id = '40740a56-ee77-5bff-8abc-2dda26b3144f' # str | The ID (UUID) of the CentralLogging.
    central_logging_ensure = ionoscloud_logging.CentralLoggingEnsure() # CentralLoggingEnsure | update CentralLogging

    try:
        # Ensure CentralLogging
        api_response = api_instance.central_put(central_id, central_logging_ensure)
        print("The response of CentralApi->central_put:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CentralApi->central_put: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **central_id** | **str**| The ID (UUID) of the CentralLogging. | 
 **central_logging_ensure** | [**CentralLoggingEnsure**](CentralLoggingEnsure.md)| update CentralLogging | 

### Return type

[**CentralLoggingRead**](CentralLoggingRead.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | CentralLogging successfully updated. |  -  |
**201** | CentralLogging successfully ensured. |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**404** | ### Not Found The resource that was requested could not be found.  |  -  |
**409** | ### Conflict The UUID is already taken by another party, follow the guides to generate UUIDs uniquely.  |  -  |
**415** | ### Unsupported Media Type The request has an unsupported media type.  |  -  |
**422** | ### Unprocessable Entity The request was well-formed but was unable to be followed due to semantic errors.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

