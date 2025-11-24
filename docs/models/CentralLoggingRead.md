# CentralLoggingRead


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID (UUID) of the CentralLogging. | 
**type** | **str** | The type of the resource. | 
**href** | **str** | The URL of the CentralLogging. | 
**metadata** | [**MetadataForCentralLogging**](MetadataForCentralLogging.md) |  | 
**properties** | [**CentralLogging**](CentralLogging.md) |  | 

## Example

```python
from ionoscloud_logging.models.central_logging_read import CentralLoggingRead

# TODO update the JSON string below
json = "{}"
# create an instance of CentralLoggingRead from a JSON string
central_logging_read_instance = CentralLoggingRead.from_json(json)
# print the JSON string representation of the object
print(CentralLoggingRead.to_json())

# convert the object into a dict
central_logging_read_dict = central_logging_read_instance.to_dict()
# create an instance of CentralLoggingRead from a dict
central_logging_read_from_dict = CentralLoggingRead.from_dict(central_logging_read_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


