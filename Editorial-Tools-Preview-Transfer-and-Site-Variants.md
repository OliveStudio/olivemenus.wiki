# JSON transfer and site variants

[Editorial tools preview](https://github.com/OliveStudio/olivemenus/wiki/Editorial-Tools-Preview)

Use JSON transfer to move a menu between Craft projects. Use site variants to keep a shared structure across sites in the same project while editing local labels and links.

## Transfer a menu

1. Open the menu's actions and select **Export JSON**.
2. At the destination, select the target site and click **Import menu**.
3. Choose the JSON file, then select **Review import**.
4. Review the item count, any warnings and the proposed menu name and handle. Select **Create menu** when ready.

![Menu actions with Export JSON ready to select](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-export.png)

![Import review with item count, new menu name and handle, and confirmation](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-import.png)

Prepare the destination's content, field layouts and matching references before importing. The review lists unresolved or unsupported data. The importer creates a new menu on the selected site.

Portable files include supported scalar native field values. Native relation fields and Matrix can depend on records specific to the source installation. Review any skipped fields and fill them in on the destination before publishing the menu in your templates.

## Create and sync a site variant

1. Open the source menu's actions and select **Site variants**.
2. Find the destination site and select **Create variant**.
3. Edit the new site's labels, destinations and native field content.
4. After updating the source menu, return to **Site variants** and select **Sync structure** for that site.

![Site variants in Craft showing the French menu and Sync structure action](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-site-variants.png)

Sync adds newly shared items and updates the order and nesting of shared items. Existing local labels, destination links, field values and additional items stay available. Linked destination content must exist on the site where it is displayed. Publish or discard the destination's draft before syncing.
