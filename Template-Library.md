To increase productivity of our app development teams while ensuring a compliant state of all cloud assets in our cloud platform, the Central Cloud Team is introducing a new service called **Template Library**.

The service provides a repository of reusable, dynamic, and security hardened **resource manager templates** that you could use to build your deployments. All artifacts in this library are fully compliant with our "cloud governance framework". The library is based on [template specs](https://github.com/Azure/template-specs), a new capability in Azure Resource Manager that allows developers to refer to these artifacts in form of `ResourceId` that could be referenced in in a similar way as _linked templates_ without a need to stage them to e.g. Azure Blob storage or expose them in a public repository.

## Developer onboarding

Every developer in Contoso was onboarded automatically (via group membership) to this Library. You can visit [this Resource Group](/subscriptions/74729c08-12f9-49fc-9817-39e6af4041d1/resourceGroups/contoso-template-library-qa-rg) to see the content.

## Referencing artifacts in your code

Follow [this guide](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/template-specs-deploy-linked-template?tabs=azure-powershell) from Microsoft to see, how you can author your `master template` and reference template specs in your code.

## Onboarding your service principals

Since many AppDev teams at Contoso have adopted Continuous Deployment practice, using your user credentials is not an option for Production environment. There is a straightforward way you could onboard your **service principal** that was configured as e.g. a Service Connection in Azure Pipelines or a GitHub secret for GitHub Actions.

1. Create a new branch in **Central Cloud Team** GitHub [repo](https://github.com/pazdedav/iac-meetup-arm).
2. Modify `contoso-template-library.prod.parameters.json` file by adding **objectId** of your Service Principal as new array member of `servicePrincipals` parameter value. You can create your SP by using e.g. `az ad sp create-for-rbac --name "{sp-name}" --sdk-auth` command.
3. Create a Pull Request and specify your projectId and costPollId in the description.
4. When the request is reviewed and approved by our team, it will trigger a workflow that will assign a `Reader` role to your SP in the context of the Resource Group hosting the Template Library.

![Diagram](img/template-specs-diagram-1.png)

## Feedback

Please create issues in our repo to report any problems or log feature requests. Thank you.


