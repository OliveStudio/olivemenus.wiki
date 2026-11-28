# Drafts, preview and revision history

[Editorial tools](https://github.com/OliveStudio/olivemenus/wiki/Editorial-Tools)

Use a draft to prepare and review changes to a published menu. Use the live editor when a change should go out immediately.

## Prepare and publish a draft

1. Open a menu and select **Create draft**.
2. Edit the links and structure, then select **Save draft**.
3. Open **Preview saved draft** to inspect the saved links, hierarchy and visible items.
4. Return to the draft and select **Publish saved draft** when it is ready. Use **Discard draft** to end the edit without publishing.

Preview takes place in the Craft control panel. It evaluates the selected version for your account and the current time. Your site's Twig and CSS govern how the final navigation looks on the website.

![Saved draft preview with the menu and nested links in Craft](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-preview.png)

If another editor saves the draft first, reload it and reapply your intended changes. If the live menu changes while a draft is open, compare both versions before starting a new draft. Publication is blocked when the live menu has changed since the draft started.

## Review or restore a published version

1. Open **Revision history** from the menu editor.
2. Select **Preview** on the version you want to inspect.
3. Select **Restore as draft** to put that version in the draft editor.
4. Review the draft, make any required changes, and select **Publish saved draft** to apply it.

![Revision history with Preview and Restore as draft actions](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-history.png)

Publish or discard the current draft before restoring a revision. A restored version resolves its linked content against the current Craft site. Check the preview if destination entries or assets have changed since the original publication.

![A restored menu in the draft editor with its saved preview and publish controls](https://raw.githubusercontent.com/wiki/OliveStudio/olivemenus/images/editorial-preview/editorial-restore.png)

## Edit native fields

Menu and node field edits have a separate live editor. Finish the current tree draft before using **Save field content**. Revision history includes the previous menu and node field values. If fields or entry types used by a revision have since changed, review the restored draft and resolve any publication errors before publishing.
