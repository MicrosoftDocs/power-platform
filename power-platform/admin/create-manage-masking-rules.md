---
title: Create and manage masking rules
description: Learn how to create and manage masking rules in Microsoft Power Apps.
ms.component: pa-admin
ms.date: 11/30/2026
ms.topic: overview
ms.custom: "admin-security"
author: paulliew
ms.subservice: admin
ms.author: paulliew
ms.contributor: yogupt
ms.reviewer: ellenwehrle
ai-usage: ai-assisted
search.audienceType: 
  - admin
contributors:
  - srpoduri
  - Mattp123
---
 
# Create and manage masking rules

Data masking helps protect sensitive information during customer interactions and prevents data leaks. Data masking, also known as de-identification or obfuscation, replaces sensitive data with masked strings. The masked strings ensure that the original, unmasked values remain hidden. Only authorized users can read the unmasked values—one record at a time. In the context of customer interactions, frontline support users are prevented from exposing sensitive information like credit card numbers, social security numbers, or any personal data.

## How does masking work?

- You create *masking rules* to set how sensitive information should be masked.

- These rules use *regular expressions* to identify specific patterns, for example a credit card number, social security number, and email address.

- These patterns are detected and the sensitive columns are replaced with masked characters when the row is retrieved.

## Prerequisite

The environment must be a [managed environments](managed-environment-overview.md) in order to [add a masking rule to a secured column](create-manage-masking-rules.md#add-a-masking-rule-to-a-secured-column). 

## Create masking rules

Use a predefined set of masking rules to get started, or create your own.

1. Create a solution: [Create a solution in Power Apps](/power-apps/maker/data-platform/create-solution).

1. Create a new component: [Create objects in a solution](/power-apps/maker/data-platform/create-solution#create-objects-in-a-solution).

1. Select the **Security** menu option and choose **Secured masking rule**.  

   :::image type="content" source="media/create-and-manage-masking-rules/security-masking-rule-menu.png " alt-text="Screenshot showing the location of the Secured masking rule button in Power Apps.":::

   The **New Masking Rule** form appears.

1. In this form, enter a rule **Name** in this format: `prefix_name` where `prefix` can be `CLS_` or `New_`.

   :::image type="content" source="media/create-and-manage-masking-rules/new-masking-rule-form.png" alt-text="Screenshot that shows the New masking rule form and some example column values." lightbox="media/create-and-manage-masking-rules/new-masking-rule-form.png":::

1. Enter a **Display Name** and **Description**.

1. Enter a **Regular Expression**, chosen from the [Regular Expression Language](/dotnet/standard/base-types/regular-expression-language-quick-reference).  

   For example, to mask the first five digits of a social security number, use: `\d(?=\d{2}-\d{2}-\d{4}|\d-\d{2}-\d{4}|-\d{2}-\d{4}|\d-\d{4}|-\d{4})`

   > [!NOTE]
   > Your regular expression can have multiple masking rules separated by a pipe `|`.
   >
   > **Example**: `\d(?=\d{2}-\d{2}-\d{4}|\d-\d{2}-\d{4}|-\d{2}-\d{4}|\d-\d{4}|-\d{4})| \S+@\S+\.\S+|[STFGM]\d{4}|(?:4[0-9]{12}(?:[0-9]{3})?|[25][1-7][0-9]{14}|6(?:011|5[0-9][0-9])[0-9]{12}|3[47][0-9]{13}|3(?:0[0-5]|[68][0-9])[0-9]{11}|(?:2131|1800|35\d{3})\d{11})`

1. Enter a **Masked Character**, for example `#`.

1. Enter an original value in the **Enter Plain Text Test Data** column, such as a social security number or email address.

1. Enter an original value in the **Enter Rich Text Test Data** column, such as a social security number or email address (for testing Text Data type with Rich text format columns).

    > [!NOTE]
    > For **Rich text** columns, take into account the raw value of the column when defining the **Regular Expression**. You can view the raw value by using the Web API to query the table columns with rich text. For example,
    > `https://<environment url>/api/data/v9.2/maskingrules(<id>)?$select=richtestdata`
    >
    > (result)
    >
    > "richtestdata": "<div class=\"ck-content\" data-wrapper=\"true\" dir=\"ltr\" style=\"--ck-image-style-spacing: 1.5em; --ck-inline-image-style-spacing: calc(var(--ck-image-style-spacing) / 2); --ck-color-selector-caption-background: hsl(0, 0%, 97%); --ck-color-selector-caption-text: hsl(0, 0%, 20%); font-family: Segoe UI; font-size: 11pt;\"><p style=\"margin: 0;\">123-45-789<//p><//div>"
>

10. Select **Save**.

    **Masked Plain Text test data** and **Masked Rich Text test data** display on the screen.

Your masked values might look like this:

| Regular expression | Original values   | Masked values   |
|--------------------------|------------------------|--------------------|
| `\d(?=\d{2}-\d{2}-\d{4}\|\d-\d{2}-\d{4}\|-\d{2}-\d{4}l\d-\d{4}\|-\d{4})`| **SSN** `123-45-6789` | **SSN** `###-##-6789` |
  |`[STFGM]\d{4}` | **AccountNbr** `S1234567z` | **AccountNbr** `#567z` |
  | `(?:4[0-9]{12}(?:[0-9]{3})?\|[25][1-7][0-9]{14}\|6[?:011\|5[0-9][0-9]](0-9){12}\|3[47][0-9]{13}\|3[?:0[0-5]\|[68][0-9]](0-9){11}\|(?:2131\|1800\|35\d{3})\d{11})` | **MasterCard** `5678912345678912` | **MasterCard** `#` |
  | `(?:4[0-9]{12}(?:[0-9]{3})?\|[25][1-7][0-9]{14}\|6[?:011\|5[0-9][0-9]](0-9){12}\|3[47][0-9]{13}\|3[?:0[0-5]\|[68][0-9]](0-9){11}\|(?:2131\|1800\|35\d{3})\d{11})` | **Visa** `4567891234567891` | **Visa** `#` |
  | `\S+@\S+\.\S+` | **Email** `name@sample.com` | **Email** `#` |

When a customer sends you an email with sensitive data and the email has this masking rule, only the masked values display in the body of the email:

   :::image type="content" source="media/create-and-manage-masking-rules/masking-rule-applied.png" alt-text="Screenshot showing the result of applying the masking rule in the body of the email.":::

## Manage masking rules

### Get the list of masking rules

1. Go to the [Power Apps portal](https://make.powerapps.com).

1. Select the environment where you want to display the list of masking rules.

1. Select **Tables** and choose the **All** filter.

1. Enter *masking rule* in the search bar.

1. Select the line Table **Masking Rule** with Name **maskingrule**.

   A list of masking rules is displayed. You can expand the list by selecting the **+ more** dropdown.

### Add a masking rule to a secured column

1. Go to [Power Apps](https://make.powerapps.com).

1. Select the [managed environment](managed-environment-overview.md) where you want to add a masking rule to a column.

1. Select **Tables** from the navigation menu and choose your preferred table with a secured column.

1. Select **Columns** under the **Schema** section.

   :::image type="content" source="media/create-and-manage-masking-rules/select-columns-schema.png" alt-text="Screenshot that shows the location of the Columns option under the Schema section." lightbox="media/create-and-manage-masking-rules/select-columns-schema.png":::

1. Select a column to open and edit it. The **Edit column** pane displays.

1. Expand **Advanced options**.

   1. Check **Enable column security** if the box isn't checked.

   1. Select the **Masking rule** dropdown.

   1. Select a masking rule.

   :::image type="content" source="media/create-and-manage-masking-rules/select-masking-rule.png" alt-text="Screenshot showing the components that need to be selected in the Edit column pane." lightbox="media/create-and-manage-masking-rules/select-masking-rule.png":::

1. Select **Save**.

> [!NOTE]
> Data types for masking rules:
>
> - Text (single-line and multi-line)
> - Number

> [!IMPORTANT]
> When a form is customized and a [component](/power-apps/maker/model-driven-apps/add-move-configure-or-delete-components-on-form#add-components-for-a-column-on-the-form), such as **Rich Text Editor Control**, is added to a masked column, the entire column is masked. Users who have permissions to read and update this column can unmask it.

### Grant permissions to a secured column with a masking rule

Grant permissions to read masked columns by using [column security profiles](/power-platform/admin/set-up-security-permissions-field#associate-security-profiles-and-set-permissions).

Grant access to users or Teams groups through column security:

:::image type="content" source="media/create-and-manage-masking-rules/edit-column-security.png" alt-text="Screenshot that shows the Edit column security panel where you can set permissions to users or Teams groups.":::

- **Read**

  **Allowed**: Read secured column is allowed. Masked values are shown if masking rule is applied to the column.

- **Read unmasked**

  **Not Allowed**: When **Read** is allowed and **Read unmasked** isn't allowed, masked values are shown. [Learn more about viewing unmasked data](#options-for-viewing-masked-columns)

  **One Record**: Users are allowed to read unmasked values. Unmasked values are only returned when you request one record at a time. These values should be allowed for users who manage and maintain secured columns.

  **All records**: Users are allowed to retrieve and read multiple records with unmasked values. This setting is highly privileged. **Read unmasked** should only be allowed for backend services that require unmasked values for backend processing.

- **Update**
  
  **Allowed**: Users are allowed to update records.

- **Create**

  **Allowed**: Users are allowed to create records.
  
> [!NOTE]
> Regular and application users with **Read** and **Read unmasked** permissions get masked values by default. To read unmasked values, go to [options for viewing masked columns](#options-for-viewing-masked-columns).

> [!Important]
> System administrators are authorized to read unmasked values through the system-managed **System Administrator** column security profile, which has **Read unmasked** set to **All records**. This permission doesn't cause unmasked values to be returned automatically. Normal reads continue to return the masked value; retrieving the original value requires an explicit unmask request [options for viewing masked columns](#options-for-viewing-masked-columns).

### View all columns that have a masking rule

You can get a list of all secured columns from all tables with masking rules.

1. Go to the [Power Apps portal](https://make.powerapps.com).

1. Select the environment where you want to view all the columns with masking rule.

1. Select **Tables** and choose the **All** filter.

1. Enter *attributemaskingrule* in the search bar.

1. Select the **AttributMaskingRule** table.

   A list of columns with masking rules is displayed. You can expand the list by selecting the **+ more** dropdown.

### How are masked columns displayed?

If you have permission to **Read** unmasked columns, you see masked values by default here:

| **Column type** | **Masked columns returned with masked values?** |
|----------------|-------------------------------------------------|
| Grid           | Always                                          |
| Form           | Always                                          |
| Copilot        | Always                                          |
| Excel report   | Always                                          |

> [!NOTE]
> Audit log shows masked values in the before-and-after update events. Grant reading audit logs to only authorized users.

### Options for viewing masked columns

When you configure column security to allow reading unmasked data, a developer can write code that shows unmasked data by using the [UnMaskedData optional parameter](/power-apps/developer/data-platform/optional-parameters?tabs=webapi#return-unmasked-data). [Learn how to retrieve unmasked data](/power-apps/developer/data-platform/column-level-security#retrieve-unmasked-data).

#### Read unmasked values in canvas apps

In a canvas app, use the [Dataverse.Unmask function](../power-fx/reference/function-dataverse-unmask.md) to request the unmasked value of a secured column for one Dataverse record. Unlike the model-driven form eye-icon interaction described in the next section, you use a Power Fx formula to display the value in your app.

The user's existing table and record access, column **Read** permission, and appropriate **Read unmasked** permission still apply. The function doesn't grant access, update the original value, or change the masking rule.

For example, if `Gallery1` displays saved records from a single Dataverse table with a secured column named `'Sensitive reference'`, this formula requests the selected record's unmasked value:

```powerfx
Dataverse.Unmask( Gallery1.Selected, 'Sensitive reference' )
```

For setup and a reveal-and-hide interaction, see [Reveal a masked Dataverse column value](/power-apps/maker/canvas-apps/dataverse-unmask).

#### Reading unmasked values on the form

Users who have permission to [read unmasked fields](#grant-permissions-to-a-secured-column-with-a-masking-rule) see a button to read the unmasked values on the form.

:::image type="content" source="media/eye-icon.png" alt-text="Select the eye icon to read the unmasked values on the form." lightbox="media/eye-icon.png":::

To read the unmasked values, select the **Read** icon (:::image type="content" source="media/create-and-manage-masking-rules/icon-read.png" alt-text="A screenshot of the Read icon.":::).

All read unmasked value requests are audited.

> [!NOTE]
> The **Read** icon is currently visible only to users with the System Administrator security role with **Read Unmasked** permissions. Microsoft is working on enabling visibility for nonadministrator users in an upcoming update.

#### Creating and updating unmasked values on the form

When you create a new record, enter the sensitive field as unmasked values. After you save, the form automatically refreshes, and the sensitive field is immediately masked.

To update the field, you need the [**allowed read unmasked** and **allowed update** permissions](#grant-permissions-to-a-secured-column-with-a-masking-rule).

Select the read unmasked field button to get the unmasked value, then update the field and save.

### Audit logs on masked fields

All create and update record events show the before and after values as masked values.

:::image type="content" source="media/audit-1-image.png" alt-text="All create and update record events show the before and after values as masked values." lightbox="media/audit-1-image.png":::

The audit log also records the unmasked value for read operations.

:::image type="content" source="media/audit-2-image.png" alt-text="The audit log records the unmasked value for read operations." lightbox="media/audit-2-image.png":::

## Known limitations and unsupported scenarios

### Creating and updating unmasked values on the form

When you create a new record, enter the sensitive column as unmasked values. After you save the record, the form automatically refreshes, and the sensitive column is immediately masked. You can update the column, but ensure that you enter the unmasked values.

### Embedded images in rich text data

If you use rich text format in a large text area, like an email body, and accept embedded images, the masking rules continue to apply to the image, making it unreadable.

### Form with added components

When you customize a form and add a [component](/power-apps/maker/model-driven-apps/add-move-configure-or-delete-components-on-form#add-components-for-a-column-on-the-form), such as **Rich Text Editor Control**, to a masked column, the entire column is masked. Users who have permissions to read and update this column can unmask it.


## Related articles

[Column-level security to control access](field-level-security.md)
