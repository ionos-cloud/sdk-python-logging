# CentralLoggingCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metadata** | **dict[str, object]** | Metadata | [optional] 
**properties** | [**CentralLogging**](CentralLogging.md) |  | 

## Example

```python
from ionoscloud_logging.models.central_logging_create import CentralLoggingCreate

# TODO update the JSON string below
json = "{}"
# create an instance of CentralLoggingCreate from a JSON string
central_logging_create_instance = CentralLoggingCreate.from_json(json)
# print the JSON string representation of the object
print(CentralLoggingCreate.to_json())

# convert the object into a dict
central_logging_create_dict = central_logging_create_instance.to_dict()
# create an instance of CentralLoggingCreate from a dict
central_logging_create_from_dict = CentralLoggingCreate.from_dict(central_logging_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


