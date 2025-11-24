# CentralLoggingReadList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID of the list of CentralLogging resources. | 
**type** | **str** | The type of the resource. | 
**href** | **str** | The URL of the list of CentralLogging resources. | 
**items** | [**list[CentralLoggingRead]**](CentralLoggingRead.md) | The list of CentralLogging resources. | [optional] 

## Example

```python
from ionoscloud_logging.models.central_logging_read_list import CentralLoggingReadList

# TODO update the JSON string below
json = "{}"
# create an instance of CentralLoggingReadList from a JSON string
central_logging_read_list_instance = CentralLoggingReadList.from_json(json)
# print the JSON string representation of the object
print(CentralLoggingReadList.to_json())

# convert the object into a dict
central_logging_read_list_dict = central_logging_read_list_instance.to_dict()
# create an instance of CentralLoggingReadList from a dict
central_logging_read_list_from_dict = CentralLoggingReadList.from_dict(central_logging_read_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


