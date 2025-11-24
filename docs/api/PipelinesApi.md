# ionoscloud_logging.PipelinesApi

All URIs are relative to *https://logging.de-fra.ionos.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**pipelines_delete**](PipelinesApi.md#pipelines_delete) | **DELETE** /pipelines/{pipelineId} | Delete Pipeline
[**pipelines_find_by_id**](PipelinesApi.md#pipelines_find_by_id) | **GET** /pipelines/{pipelineId} | Retrieve Pipeline
[**pipelines_get**](PipelinesApi.md#pipelines_get) | **GET** /pipelines | Retrieve all Pipelines
[**pipelines_patch**](PipelinesApi.md#pipelines_patch) | **PATCH** /pipelines/{pipelineId} | Updates Pipeline
[**pipelines_post**](PipelinesApi.md#pipelines_post) | **POST** /pipelines | Create Pipeline


# **pipelines_delete**
> pipelines_delete(pipeline_id)

Delete Pipeline

Deletes the specified Pipeline.

### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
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
    api_instance = ionoscloud_logging.PipelinesApi(api_client)
    pipeline_id = 'f72521ba-1590-5998-bf96-6eb997a5887d' # str | The ID (UUID) of the Pipeline.

    try:
        # Delete Pipeline
        api_instance.pipelines_delete(pipeline_id)
    except Exception as e:
        print("Exception when calling PipelinesApi->pipelines_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pipeline_id** | **str**| The ID (UUID) of the Pipeline. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Deleting Pipeline was successful. |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**404** | ### Not Found The resource that was requested could not be found.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelines_find_by_id**
> PipelineRead pipelines_find_by_id(pipeline_id)

Retrieve Pipeline

Returns the Pipeline by ID.

### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.pipeline_read import PipelineRead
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
    api_instance = ionoscloud_logging.PipelinesApi(api_client)
    pipeline_id = 'f72521ba-1590-5998-bf96-6eb997a5887d' # str | The ID (UUID) of the Pipeline.

    try:
        # Retrieve Pipeline
        api_response = api_instance.pipelines_find_by_id(pipeline_id)
        print("The response of PipelinesApi->pipelines_find_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PipelinesApi->pipelines_find_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pipeline_id** | **str**| The ID (UUID) of the Pipeline. | 

### Return type

[**PipelineRead**](PipelineRead.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Getting Pipeline was successful. |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**404** | ### Not Found The resource that was requested could not be found.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelines_get**
> PipelineReadList pipelines_get(offset=offset, limit=limit, order_by=order_by)

Retrieve all Pipelines

This endpoint enables retrieving all Pipelines using
pagination and optional filters.


### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.pipeline_read_list import PipelineReadList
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
    api_instance = ionoscloud_logging.PipelinesApi(api_client)
    offset = 0 # int | The first element (of the total list of elements) to include in the response. Use this parameter together with the limit for pagination. (optional) (default to 0)
    limit = 100 # int | The maximum number of elements to return. Use this parameter together with the offset for pagination. (optional) (default to 100)
    order_by = -createdDate # str | The field to order the results by. If not provided, the results will be ordered by the default field. (optional) (default to -createdDate)

    try:
        # Retrieve all Pipelines
        api_response = api_instance.pipelines_get(offset=offset, limit=limit, order_by=order_by)
        print("The response of PipelinesApi->pipelines_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PipelinesApi->pipelines_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| The first element (of the total list of elements) to include in the response. Use this parameter together with the limit for pagination. | [optional] [default to 0]
 **limit** | **int**| The maximum number of elements to return. Use this parameter together with the offset for pagination. | [optional] [default to 100]
 **order_by** | **str**| The field to order the results by. If not provided, the results will be ordered by the default field. | [optional] [default to -createdDate]

### Return type

[**PipelineReadList**](PipelineReadList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returned all requested Pipelines successfully.  |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelines_patch**
> PipelineRead pipelines_patch(pipeline_id, pipeline_patch)

Updates Pipeline

Changes Pipeline with the provided ID.
Values provides will replace the existing data.


### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.pipeline_patch import PipelinePatch
from ionoscloud_logging.models.pipeline_read import PipelineRead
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
    api_instance = ionoscloud_logging.PipelinesApi(api_client)
    pipeline_id = 'f72521ba-1590-5998-bf96-6eb997a5887d' # str | The ID (UUID) of the Pipeline.
    pipeline_patch = ionoscloud_logging.PipelinePatch() # PipelinePatch | patch Pipeline

    try:
        # Updates Pipeline
        api_response = api_instance.pipelines_patch(pipeline_id, pipeline_patch)
        print("The response of PipelinesApi->pipelines_patch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PipelinesApi->pipelines_patch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pipeline_id** | **str**| The ID (UUID) of the Pipeline. | 
 **pipeline_patch** | [**PipelinePatch**](PipelinePatch.md)| patch Pipeline | 

### Return type

[**PipelineRead**](PipelineRead.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline successfully updated. |  -  |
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

# **pipelines_post**
> PipelineRead pipelines_post(pipeline_create)

Create Pipeline

Creates a new Pipeline.

The full Pipeline needs to be provided to create the object.
Optional data will be filled with defaults or left empty.


### Example

* Bearer (JWT) Authentication (tokenAuth):

```python
import ionoscloud_logging
from ionoscloud_logging.models.pipeline_create import PipelineCreate
from ionoscloud_logging.models.pipeline_read import PipelineRead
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
    api_instance = ionoscloud_logging.PipelinesApi(api_client)
    pipeline_create = ionoscloud_logging.PipelineCreate() # PipelineCreate | Pipeline to create.

    try:
        # Create Pipeline
        api_response = api_instance.pipelines_post(pipeline_create)
        print("The response of PipelinesApi->pipelines_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PipelinesApi->pipelines_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pipeline_create** | [**PipelineCreate**](PipelineCreate.md)| Pipeline to create. | 

### Return type

[**PipelineRead**](PipelineRead.md)

### Authorization

[tokenAuth](../README.md#tokenAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Pipeline successfully created. |  -  |
**400** | ### Bad Request The request send to the API was malformed.  |  -  |
**401** | ### Unauthorized The request is missing authorization information or the authorization information provided are expired.  |  -  |
**403** | ### Not Allowed The user issuing the request does not have the needed permissions.  |  -  |
**415** | ### Unsupported Media Type The request has an unsupported media type.  |  -  |
**422** | ### Unprocessable Entity The request was well-formed but was unable to be followed due to semantic errors.  |  -  |
**429** | ### Too Many Requests The user has sent too many requests in a given amount of time.  |  -  |
**500** | ### Internal Server Error An internal error occurred. We apologize for the inconvenience!  |  -  |
**503** | ### Service Unavailable The server is currently unable to handle the request due to a temporary overloading or maintenance of the server.  |  -  |
**0** | ### Unexpected Internal Server Error An unexpected internal error occurred. We apologize for the inconvenience!  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

