---
name: edit-help-center
description: Change the design or add pages in a dial0 help center. Use when the user wants to edit the help center home page, the article page or an added page, preview the result, publish it, or go back to an earlier version. 고객센터(헬프센터) 페이지를 고치거나 추가하고, 미리 보고, 공개하거나 이전 버전으로 되돌릴 때 쓴다.
---

Edits go to a draft that visitors can't see. Publishing is a separate step.

The user may have connected several dial0 workspaces. Call `list_workspaces` first. If it returns more than one, ask which one unless the user named it, and pass its `id` as `workspace` on every call.

1. Call `list_help_centers`. If there is more than one, ask which one the user means.
2. Call `get_help_page_guide` once before the first edit. It has the template syntax and limits.
3. Call `get_help_page` for the page: `home`, `article`, or the name of an added page. Keep the `version` it returns.
4. Make only the change the user asked for:
    - Use `replace_in_help_page` for a small change. `old` must match one place in the HTML exactly.
    - Use `save_help_page` to rewrite a page or add a new one. A new page needs a `title`.
    - Header, footer, colors and fonts are repeated on every page. If the user changes one of them, change it on all pages.
5. Give the user the `previewUrl`. It opens for one hour, for an owner or admin signed in to dial0.
6. Call `publish_help_center` only when the user says to publish. First show what `unpublishedChanges` lists, because publishing makes all of it live at once, including changes made by other people.

If a call fails because the design changed, read the page again and redo the edit on the new version. To undo a published design, find it with `list_help_versions`, call `restore_help_version`, show the preview, and publish when the user agrees. Restoring replaces every unpublished change, so check with the user first if there are any.

Don't invent company facts, contact details, links or image addresses. Ask the user for them.
