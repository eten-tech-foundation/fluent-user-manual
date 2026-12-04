---
title: Manage workflow
sidebar_position: 7
---

A workflow is the list of stages a chapter passes through, from Not Started to Complete. This page helps Project Managers change the stages for their project.

To learn how stages work for translators, see [How stages work](../workflow/how-stages-work.md).

## Open Manage Workflow

1. Open the project. See [Project page](../projects/project-page.md).
2. Select the three-dot button next to **Add Milestone**.
3. Select **Manage Workflow**.

:::note
Only people using the Project Manager role see this menu. Org Managers and Org Owners do not.
:::

## What you see

A list of stages from top to bottom:

- **Not Started** at the top. It is fixed.
- The middle stages, in order.
- **Complete** at the bottom. It is fixed.

Chapters go through the middle stages from top to bottom.

## Rename a stage

1. Select the stage name.
2. Type the new name.
3. Press Enter, or select outside the box, to save.

Stage names must follow these rules:

- Not empty.
- No more than 30 characters.
- Different from every other stage name, including **Not Started** and **Complete**.

If a rule is broken, a message appears under the box.

## Add a stage

1. Select **Add Stage**.
2. A stage named **New Stage** appears with its name ready to edit. Type the name you want.

New stages are added at the end of the middle stages. You can have up to 10 middle stages. When you reach the limit, **Add Stage** turns grey and says **You already have 10 stages.**

:::warning
You cannot add stages once any chapter has reached **Complete**. **Add Stage** turns grey and says **Cannot add stages once chapters have reached completion.**
:::

## Reorder stages

Drag the handle at the left of a stage to move it up or down. You can also select the handle and press the up or down arrow key.

Some stages cannot move. The first two stages (drafting and peer check) are fixed. A stage is also fixed once chapters have reached or passed it.

## Delete a stage

Select the trash icon at the right of the stage.

You can delete only stages that are not fixed and that chapters have not reached. Stages that cannot be deleted have no trash icon.

## Finish

Changes save as you make them. Select **Done** to close the window.

If the workflow cannot load, the window says **Unable to load workflow configuration from server.** and editing is turned off so stages are not duplicated by mistake.

## Effect on chapters

- The new stage names show on chapter tables, progress bars, and buttons that send a chapter on to the next stage.
- Stages that chapters already reached are protected, so work in progress is not lost.
