# Visibility and mega menus

[Editorial tools preview](https://github.com/OliveStudio/olivemenus/wiki/Editorial-Tools-Preview)

## Set visibility for a branch

Open an item's settings and find **Visibility**. In **Visible to**, choose **Everyone**, **Guests only**, **Signed-in users** or **Selected user groups**. Choose **User groups** when using the last option.

Use **Show on these sites**, **Show from** and **Hide after** when the item should appear on specific sites or during a set time. The item and all its descendants follow the combined rules. Save or publish the menu to apply them.

![Menu item visibility settings with Signed-in users selected and site and date controls](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-visibility.png)

The default GraphQL navigation response evaluates audience visibility as a guest. If you cache navigation fragments in Twig, check the signed-in and guest views of the final website.

## Display an organized menu panel

Add or edit a **Group** and open **Mega menu** in its settings. Choose **Standard list**, **2 columns**, **3 columns** or **4 columns** in **Layout**. Add an optional **Description** and nest the links under the group.

The default renderer adds classes including `.menu-item--mega`, `.menu-mega-panel`, `.menu-mega-description` and `.menu-mega-columns--3` for a three-column configuration. Style the panel in your project's CSS.

![Olive Menus demo rendering the Services group in three columns](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-mega-menu.png)

Custom Twig templates can use `item.megaMenu`. GraphQL clients can request the `columns` and `description` fields under `megaMenu`.
