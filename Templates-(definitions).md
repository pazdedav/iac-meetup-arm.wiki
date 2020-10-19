## Compliant storage account

Using **contoso-storage** template (`templateSpecs` resource) from the Template Library will deploy a Standard storage account with enforced 'HTTPS traffic' and allowing you to only choose the following values for `storageAccountType`:

- Standard_GRS (default)
- Standard_RAGRS
- Standard_GZRS
- Standard_RAGZRS

The template exposes second parameter called `storageAccountConfig`, a JSON object that has the following structure (for specifying the value in your parameters file):

```json
{
  "prefix": "contososa",
  "location": "West Europe",
  "kind": "StorageV2"
}
```

You can populate these properties as needed, but you need to ensure that:

- **prefix**
  - is max 11 characters long
  - `uniquestring()` function will [return](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions-string#uniquestring) a globally unique string (a hash) that is 13 characters long
  - storage account names can be max 24 characters long, which leaves your prefix 11 characters
  - you follow general [requirements](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules#microsoftstorage) for storage account names
