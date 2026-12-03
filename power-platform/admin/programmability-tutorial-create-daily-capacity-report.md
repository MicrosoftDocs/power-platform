---
title: "Tutorial: Create a daily capacity report | Microsoft Docs"
description: This tutorial demonstrates how to use the Power Platform API to create a daily capacity report.
author: laneswenka
ms.reviewer: ellenwehrle
ms.component: pa-admin
ms.topic: reference
ms.date: 12/01/2026
ai-usage: ai-generated
ms.subservice: admin
ms.author: laswenka
search.audienceType: 
  - admin
ms.custom:
  - sfi-image-nochange
  - sfi-ropc-nochange
---

# Tutorial: Create a daily capacity report

The Power Platform API can be used to extract various details and metadata from your Microsoft Power Platform environments  with or without a Microsoft Dataverse database. The API is used internally by various clients available today such as PowerShell.

In this tutorial, you learn how to:

- Create a Power Automate or Logic Apps workflow (Azure) or PowerShell script that authenticates with the Power Platform API.
- Call the List Environments endpoint to retrieve your Microsoft Power Platform environment details.
- Iterate through the capacity object to retrieve the actual consumption.
- Save the consumption data into a table for display.
- Compare the consumption with your tenant's total capacity.

As an example of this scenario, a customer is looking to get a handle on their capacity consumption so that they can better understand the allocation of their total tenant capacity by department. This helps the customer to perform some internal cost accounting functions and charge backs based on how much each department is consuming of the total available capacity. This customer is using the environment Description to call out the department that owns each environment.  

## Connect and variable setup

Use the following details on getting connected to the Power Platform programmatically. You can choose between an Azure experience or PowerShell scripts.

# [Azure](#tab/Azure)

### Create the workflow and set up the variables

To start off, in this tutorial we use a Logic Apps workflow. A Power Automate flow is also acceptable, and any other orchestration engine that your company prefers to use for automation. All of the calls to retrieve the data use RESTful APIs so any tooling that supports REST works with this tutorial.

Visit the Azure portal, and then create a new logic app and give it a name:

> [!div class="mx-imgBorder"] 
> ![Create a logic app.](media/capacity1.png "Create a logic app")

After that finishes provisioning, edit the workflow using the Designer and set up a Recurrence trigger to run daily:

> [!div class="mx-imgBorder"] 
> ![Set up a Recurrence trigger.](media/capacity2.png "Set up a Recurrence trigger")

Next, we need to initialize five variables:

- **SPN-Id** – This is your service principal ClientID. It's used later to perform the authentication in a service principal context. If you're using username/password context, you can skip this variable.
- **DBCapacity** – This is a Float variable for the consumed database capacity in megabytes.
- **FileCapacity** – This is a Float variable for the consumed file capacity in megabytes.
- **LogCapacity** – This is a Float variable for the consumed log capacity in megabytes.
- **SimplifiedEnvironmentArray** – This is an array variable that we populate with a few environment properties. This drastically simplifies the final HTML table report output. In the following screenshot, the action that initializes this variable is named **SimplifiedEnvironmentArray-Init**.

> [!div class="mx-imgBorder"] 
> ![Create five variables.](media/capacity3.png "Create five variables")

Next, we authenticate with Microsoft Entra and retrieve a token for calling the Power Platform API. If you haven’t completed your Microsoft Entra setup, see [Authentication - legacy](programmability-authentication.md).

In this tutorial, we're using a key vault to store our service principal secret value. In this way, an IT administrator can make this value securely available for your workflow. This is then populated in the POST call to Microsoft Entra to retrieve the token. Use an HTTP action to send the following request, where `<client-id>` is the value of the **SPN-Id** variable and `<client-secret>` is the secret from your key vault:

```HTTP
POST https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id=<client-id>&scope=https://service.powerapps.com//.default&client_secret=<client-secret>&grant_type=client_credentials
```

We then parse the Microsoft Entra token response into a typed object using this JSON schema in the 'Parse JSON' action:

```json
{
    "properties": {
        "access_token": {
            "type": "string"
        },
        "expires_in": {
            "type": "integer"
        },
        "ext_expires_in": {
            "type": "integer"
        },
        "token_type": {
            "type": "string"
        }
    },
    "type": "object"
}
```

> [!div class="mx-imgBorder"] 
> ![Parse the Microsoft Entra token response into a typed object.](media/capacity5.png "Parse the Microsoft Entra token response into a typed object")

# [PowerShell](#tab/PowerShell)

### Initialize the variables and connect to Power Platform API
Use the following script to initialize some variables that we use throughout the tutorial. Optionally, you may use Username/Password authentication but it isn't advised.

```powershell
#Install the module
Install-Module -Name Microsoft.PowerApps.Administration.PowerShell

# Set variables for your session
$TenantId = "YOUR_TENANT_GUID_FROM_Microsoft Entra ID"
$SPNId = "YOUR_AZURE_APPLICATION_REGISTRATION_CLIENT_ID"
$ClientSecret = "YOUR_AZURE_APPLICATION_CLIENT_SECRET"
$capacityDetailsList = @()

Write-Host "Creating a session against the Power Platform API"

Add-PowerAppsAccount -Endpoint prod -TenantID $TenantId -ApplicationId $SPNId -ClientSecret $ClientSecret
```
---

## Fetch environments
In this section, we fetch the environment list that you administer. This can be done via API and PowerShell.

# [Azure](#tab/Azure)

### Call the List Environments endpoint

Now is the time to call the Power Platform API. Use the List Environments endpoint to retrieve all of our environments and their metadata, specifically with the $expand parameter for capacity. This also uses the Authorization header with the Bearer Token we received in the previous section from Microsoft Entra ID. If you used username/password context, you can also enter that Bearer Token at this step as well. For more information about this endpoint, see [List environments](list-environments.md).

```HTTP
GET https://api.bap.microsoft.com/providers/Microsoft.BusinessAppPlatform/scopes/admin/environments?api-version=2020-10-01&$expand=properties.capacity,properties.addons
Authorization: Bearer <access-token>
```

> [!div class="mx-imgBorder"] 
> ![Use the List Environments endpoint to retrieve all environments and their metadata.](media/capacity6.png "Use the List Environments endpoint to retrieve all environments and their metadata")

We then parse the Power Platform API response into a typed object using this JSON schema with the 'Parse JSON' action:
```json
{
    "properties": {
        "value": {
            "items": {
                "properties": {
                    "description": {
                        "type": "string"
                    },
                    "id": {
                        "type": "string"
                    },
                    "location": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "properties": {
                        "properties": {
                            "addons": {
                                "type": "array"
                            },
                            "azureRegion": {
                                "type": "string"
                            },
                            "capacity": {
                                "items": {
                                    "properties": {
                                        "actualConsumption": {
                                            "type": "number"
                                        },
                                        "capacityType": {
                                            "type": "string"
                                        },
                                        "capacityUnit": {
                                            "type": "string"
                                        },
                                        "ratedConsumption": {
                                            "type": "number"
                                        },
                                        "updatedOn": {
                                            "type": "string"
                                        }
                                    },
                                    "required": [
                                        "capacityType",
                                        "actualConsumption",
                                        "ratedConsumption",
                                        "capacityUnit",
                                        "updatedOn"
                                    ],
                                    "type": "object"
                                },
                                "type": "array"
                            },
                            "clientUris": {
                                "properties": {
                                    "admin": {
                                        "type": "string"
                                    },
                                    "maker": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "cluster": {
                                "properties": {
                                    "category": {
                                        "type": "string"
                                    },
                                    "number": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "connectedGroups": {
                                "type": "array"
                            },
                            "createdBy": {
                                "properties": {
                                    "displayName": {
                                        "type": "string"
                                    },
                                    "id": {
                                        "type": "string"
                                    },
                                    "type": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "createdTime": {
                                "type": "string"
                            },
                            "creationType": {
                                "type": "string"
                            },
                            "databaseType": {
                                "type": "string"
                            },
                            "displayName": {
                                "type": "string"
                            },
                            "environmentSku": {
                                "type": "string"
                            },
                            "isDefault": {
                                "type": "boolean"
                            },
                            "linkedEnvironmentMetadata": {
                                "properties": {
                                    "backgroundOperationsState": {
                                        "type": "string"
                                    },
                                    "baseLanguage": {
                                        "type": "number"
                                    },
                                    "createdTime": {
                                        "type": "string"
                                    },
                                    "domainName": {
                                        "type": "string"
                                    },
                                    "friendlyName": {
                                        "type": "string"
                                    },
                                    "instanceApiUrl": {
                                        "type": "string"
                                    },
                                    "instanceState": {
                                        "type": "string"
                                    },
                                    "instanceUrl": {
                                        "type": "string"
                                    },
                                    "platformSku": {
                                        "type": "string"
                                    },
                                    "resourceId": {
                                        "type": "string"
                                    },
                                    "scaleGroup": {
                                        "type": "string"
                                    },
                                    "uniqueName": {
                                        "type": "string"
                                    },
                                    "version": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "protectionStatus": {
                                "properties": {
                                    "keyManagedBy": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "provisioningState": {
                                "type": "string"
                            },
                            "retentionDetails": {
                                "properties": {
                                    "backupsAvailableFromDateTime": {
                                        "type": "string"
                                    },
                                    "retentionPeriod": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "retentionPeriod": {
                                "type": "string"
                            },
                            "runtimeEndpoints": {
                                "properties": {
                                    "microsoft.ApiManagement": {
                                        "type": "string"
                                    },
                                    "microsoft.BusinessAppPlatform": {
                                        "type": "string"
                                    },
                                    "microsoft.CommonDataModel": {
                                        "type": "string"
                                    },
                                    "microsoft.Flow": {
                                        "type": "string"
                                    },
                                    "microsoft.PowerApps": {
                                        "type": "string"
                                    },
                                    "microsoft.PowerAppsAdvisor": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            },
                            "states": {
                                "properties": {
                                    "management": {
                                        "properties": {
                                            "id": {
                                                "type": "string"
                                            }
                                        },
                                        "type": "object"
                                    },
                                    "runtime": {
                                        "properties": {
                                            "id": {
                                                "type": "string"
                                            }
                                        },
                                        "type": "object"
                                    }
                                },
                                "type": "object"
                            },
                            "updateCadence": {
                                "properties": {
                                    "id": {
                                        "type": "string"
                                    }
                                },
                                "type": "object"
                            }
                        },
                        "type": "object"
                    },
                    "type": {
                        "type": "string"
                    }
                },
                "required": [
                    "id",
                    "type",
                    "location",
                    "name",
                    "properties"
                ],
                "type": "object"
            },
            "type": "array"
        }
    },
    "type": "object"
}
```

> [!div class="mx-imgBorder"] 
> ![Parse the Power Platform API response into a typed object.](media/capacity7.png "Parse the Power Platform API response into a typed object")

# [PowerShell](#tab/PowerShell)

### Pass capacity flag
Use the following script to pull a list of all environments you're the administrator over. Use the `-Capacity` switch to add capacity consumption information to each environment that's returned. The cmdlet returns capacity information only when you list environments. It doesn't return capacity information when you get a single environment by using `-EnvironmentName`.

If PowerShell reports that it can't find a parameter that matches `Capacity`, update to the latest version of the module by running `Update-Module -Name Microsoft.PowerApps.Administration.PowerShell`. For more information, see [Get-AdminPowerAppEnvironment](/powershell/module/microsoft.powerapps.administration.powershell/get-adminpowerappenvironment).

```powershell
#fetch environment list with capacity populated. This is only possible when calling full environment list
$environmentsList = Get-AdminPowerAppEnvironment -Capacity
```
---

## Iterate through the Capacity object
This is the most complex part of the tutorial. Here we use a loop inside of a loop to iterate each environment in the List Environment response, and each environment has an array of capacity details that we iterate as well. This lets us capture the necessary information for each environment row in our capacity report table.

# [Azure](#tab/Azure)

### For-each and parsing

Let’s take this step by step. First, we use a For Each control using the ‘value’ of the Parse-List-Response output:

> [!div class="mx-imgBorder"] 
> ![Use a For Each control using the value of the Parse-List-Response output.](media/capacity8.png "Use a For Each control using the value of the Parse-List-Response output")

Then we parse this single environment into a typed object using this JSON schema:

```json
{
    "properties": {
        "description": {
            "type": "string"
        },
        "id": {
            "type": "string"
        },
        "location": {
            "type": "string"
        },
        "name": {
            "type": "string"
        },
        "properties": {
            "properties": {
                "addons": {
                    "type": "array"
                },
                "azureRegion": {
                    "type": "string"
                },
                "capacity": {
                    "items": {
                        "properties": {
                            "actualConsumption": {
                                "type": "number"
                            },
                            "capacityType": {
                                "type": "string"
                            },
                            "capacityUnit": {
                                "type": "string"
                            },
                            "ratedConsumption": {
                                "type": "number"
                            },
                            "updatedOn": {
                                "type": "string"
                            }
                        },
                        "required": [
                            "capacityType",
                            "actualConsumption",
                            "ratedConsumption",
                            "capacityUnit",
                            "updatedOn"
                        ],
                        "type": "object"
                    },
                    "type": "array"
                },
                "clientUris": {
                    "properties": {
                        "admin": {
                            "type": "string"
                        },
                        "maker": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "cluster": {
                    "properties": {
                        "number": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "connectedGroups": {
                    "type": "array"
                },
                "createdBy": {
                    "properties": {
                        "displayName": {
                            "type": "string"
                        },
                        "id": {
                            "type": "string"
                        },
                        "type": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "createdTime": {
                    "type": "string"
                },
                "creationType": {
                    "type": "string"
                },
                "databaseType": {
                    "type": "string"
                },
                "displayName": {
                    "type": "string"
                },
                "environmentSku": {
                    "type": "string"
                },
                "isDefault": {
                    "type": "boolean"
                },
                "linkedEnvironmentMetadata": {
                    "properties": {
                        "backgroundOperationsState": {
                            "type": "string"
                        },
                        "baseLanguage": {
                            "type": "integer"
                        },
                        "createdTime": {
                            "type": "string"
                        },
                        "domainName": {
                            "type": "string"
                        },
                        "friendlyName": {
                            "type": "string"
                        },
                        "instanceApiUrl": {
                            "type": "string"
                        },
                        "instanceState": {
                            "type": "string"
                        },
                        "instanceUrl": {
                            "type": "string"
                        },
                        "resourceId": {
                            "type": "string"
                        },
                        "scaleGroup": {
                            "type": "string"
                        },
                        "uniqueName": {
                            "type": "string"
                        },
                        "version": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "protectionStatus": {
                    "properties": {
                        "keyManagedBy": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "provisioningState": {
                    "type": "string"
                },
                "retentionDetails": {
                    "properties": {
                        "backupsAvailableFromDateTime": {
                            "type": "string"
                        },
                        "retentionPeriod": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "retentionPeriod": {
                    "type": "string"
                },
                "runtimeEndpoints": {
                    "properties": {
                        "microsoft.ApiManagement": {
                            "type": "string"
                        },
                        "microsoft.BusinessAppPlatform": {
                            "type": "string"
                        },
                        "microsoft.CommonDataModel": {
                            "type": "string"
                        },
                        "microsoft.Flow": {
                            "type": "string"
                        },
                        "microsoft.PowerApps": {
                            "type": "string"
                        },
                        "microsoft.PowerAppsAdvisor": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "states": {
                    "properties": {
                        "management": {
                            "properties": {
                                "id": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "runtime": {
                            "properties": {
                                "id": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        }
                    },
                    "type": "object"
                },
                "updateCadence": {
                    "properties": {
                        "id": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                }
            },
            "type": "object"
        },
        "type": {
            "type": "string"
        }
    },
    "type": "object"
}
```
Next, we use another For Each control using the ‘capacity’ of the Parse-CurrentItem output. Then we add a Parse JSON action named Parse-Capacity that parses the current capacity item into a typed object using this JSON schema:

```json
{
    "properties": {
        "actualConsumption": {
            "type": "number"
        },
        "capacityType": {
            "type": "string"
        },
        "capacityUnit": {
            "type": "string"
        },
        "ratedConsumption": {
            "type": "number"
        },
        "updatedOn": {
            "type": "string"
        }
    },
    "type": "object"
}
```

> [!div class="mx-imgBorder"] 
> ![For Each control using the capacity of the Parse-CurrentItem output.](media/capacity9.png "For Each control using the capacity of the Parse-CurrentItem output")

Now we can use the Switch control on the CapacityType property from the Parse-Capacity output. This is either the value of ‘Database’, ‘File’, or ‘Log’. Under each switch case, capture the related ‘actualConsumption’ property into the related variable.  In the following case, you see we're capturing Database capacity:

> [!div class="mx-imgBorder"] 
> ![Use the Switch control on the CapacityType property from the Parse-Capacity output.](media/capacity10.png "Use the Switch control on the CapacityType property from the Parse-Capacity output")

As the last step in the ‘For each environment’ loop, we now can capture the environment details for this row in the report. Add an Append to array variable action that appends to the **SimplifiedEnvironmentArray** variable. For the value, enter a JSON object with the following properties, and select the matching variable or dynamic content for each one:

| Property | Value |
| --- | --- |
| `DBCapacityConsumedMB` | The **DBCapacity** variable |
| `DisplayName` | **displayName** from the Parse-CurrentItem output |
| `EnvironmentId` | **name** from the Parse-CurrentItem output |
| `EnvironmentType` | **environmentSku** from the Parse-CurrentItem output |
| `FileCapacityConsumedMB` | The **FileCapacity** variable |
| `LogCapacityConsumedMB` | The **LogCapacity** variable |

> [!div class="mx-imgBorder"] 
> ![Capture the environment details.](media/capacity11.png "Capture the environment details")

# [PowerShell](#tab/PowerShell)

### Construct detailed capacity array
Construct a PSObject that contains relevant properties from each pass through the environment objects.

```powershell
foreach($environment in $environmentsList)
{
    Write-Host "Traversing environment " $environment.DisplayName " capacity metadata..."
    #Write-Host $environment
   
    foreach($capacityObject in $environment.Capacity)
    {
        $EnvironmentCapacity = New-Object -TypeName PSObject `
        | Add-Member -PassThru -MemberType NoteProperty -Name EnvironmentName -Value $environment.DisplayName `
        | Add-Member -PassThru -MemberType NoteProperty -Name Description -Value $environment.Description `
        | Add-Member -PassThru -MemberType NoteProperty -Name Type -Value $environment.EnvironmentType `
        | Add-Member -PassThru -MemberType NoteProperty -Name ActualConsumption -Value $capacityObject.actualConsumption `
        | Add-Member -PassThru -MemberType NoteProperty -Name CapacityType -Value $capacityObject.capacityType `
        | Add-Member -PassThru -MemberType NoteProperty -Name CapacityUnit -Value $capacityObject.capacityUnit `
        | Add-Member -PassThru -MemberType NoteProperty -Name UpdatedOn -Value $capacityObject.updatedOn
        
        $capacityDetailsList += $EnvironmentCapacity
    }
    
    Write-Host "==============================="
    
}
```

---
## Build report table
Congratulations, you’ve now made it to the easy part! Now that we have our fully populated and simplified environment capacity array, we can display it in tabular format.

# [Azure](#tab/Azure)

### Use the HTML Table connector
> [!div class="mx-imgBorder"] 
> ![Pass value to the Create HTML table connector.](media/capacity12.png "Pass value to the Create HTML table connector")

Running the logic app, we can now see the output of the HTML table report:

> [!div class="mx-imgBorder"] 
> ![Output of the HTML table report.](media/capacity13.png "Output of the HTML table report")

The report could be optionally emailed to stakeholders in this example for Cost Accounting purposes, or the data could be saved into a database for further analysis and historical trending.  

# [PowerShell](#tab/PowerShell)

### Output to a table
Congratulations, you’ve now made it to the easy part! Now that we have our fully populated and simplified environment array, we can pass our array to the Format-Table commandlet for output:

```powershell
$capacityDetailsList | Format-Table -AutoSize
```

---

## Compare consumption with total tenant capacity

The List Environments response shows how much capacity each environment consumes, but it doesn't show your tenant's total capacity. To compare consumption with your tenant's total Database, File, and Log capacity, use the [Get Tenant Capacity Details](/rest/api/power-platform/licensing/tenant-capacity-details/get-tenant-capacity-details) operation of Power Platform API:

```HTTP
GET https://api.powerplatform.com/licensing/tenantCapacity?api-version=2024-10-01
Authorization: Bearer <access-token>
```

This request uses a token for Power Platform API, with the scope `https://api.powerplatform.com/.default`, not the token that you got earlier in this tutorial. To set up authentication for Power Platform API, see [Authentication](programmability-authentication-v2.md).

The response includes a `tenantCapacities` array with one entry for each capacity type. Each entry includes these properties:

- `capacityType`: The type of capacity, such as `Database`, `File`, or `Log`.
- `capacityUnits`: The unit of measure, such as `MB`.
- `totalCapacity`: Your tenant's total capacity of this type.
- `consumption`: Your tenant's consumption of this type. The `actual` property contains the actual consumption.

You can also get these details by using the [pac licensing get-tenant-capacity-details](../developer/cli/reference/licensing.md#pac-licensing-get-tenant-capacity-details) command in the Power Platform CLI. This command is in preview.
