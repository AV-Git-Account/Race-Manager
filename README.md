# Race Manager

Race Manager is a standalone HTML app for planning a race as a sequence of blocks. Blocks can use driver seed ranges from earlier blocks, and a Finish block can collect and sort an overall result.

## Open the app

Open `Race Manager.html` in a modern web browser. No installation, server, or internet connection is required.

Your plan is saved automatically in the browser on your device. It is not automatically shared with other browsers or devices, so use **Export** to keep a backup or move a plan.

## Create a race plan

1. Enter a name in **Plan name**.
2. Set the number of starting drivers in the **Driver List** block using **Driver seed count**, then select **Save**.
3. Select **Add a block** to add a stage.
4. Enter the block's name and combined ID/output prefix:
   - The unique ID must contain two letters followed by a digit, for example `QF1`.
   - The ID also labels the variables produced by the block, such as `QF1.1`.
5. Add one or more input ranges from earlier blocks. Select the source block, enter the seed number(s), then choose **Add single**, **Add range**, or **All** to add every output from that block. The input count is shown in the form and block list, and sets the output range automatically, starting at 1.
6. Select **Add block** to save. Blocks are automatically numbered in sequence.

Race Manager organizes the ranges and dependencies; it does not calculate race outcomes automatically.

### Block formats

Each regular stage has a format selector. Available formats are:

- Round Robin
- Euro Round Robin
- Custom Set
- Step Up
- Qualifying
- RACE: QUALIFYING
- RACE: MAIN RACE
- RACE: SEMI FINAL
- RACE: FINAL
- RACE: OTHER RACE FROM RCAi RACE EDITOR

### Edit, reorder, and add notes

- Select **Edit** on a stage to change its details or input ranges.
- Use the up/down arrows to reorder stages. A stage cannot be moved ahead of a block it depends on.
- Select **Notes** on a block to open its notes editor.
- A block cannot be removed while later blocks still use it as an input. Remove those input ranges first.

## View the flowchart

Select **Show flow chart** above the block list to see block dependencies, input ranges, outputs, and stage formats. The total input count appears beside each **Inputs** heading, and each source's listed ranges share a combined variable count in parentheses. Select the toggle again to return to the block list. The chart can scroll horizontally for longer plans.

Select **Print** beside the view toggle to print the currently displayed block list or flowchart. Switch views before printing if you want to print the other layout, and choose portrait or landscape in the print dialog.

## Finish block

Select **Add finish block** to add the overall result at the end of the sequence. Use **Edit variables** to add input ranges from earlier blocks.

Set **Sort by** for each range in the Finish block's **Edit variables** panel:

- **Laps** sorts by lap count, highest first.
- **Time** sorts by time, fastest first.
- **Order** keeps the seeds in their original range order.

Ranges remain grouped in the order they were added, and each range is sorted independently. Enter lap counts as non-negative whole numbers. Enter times as `m:ss` or `m:ss.mmm` (for example, `1:23.456`), or as `h:mm:ss` / `h:mm:ss.mmm` (for example, `1:02:03.456`). The Finish results can be collapsed or expanded with the button in the block; printing the list respects that setting.

## Start a new plan, import, and export

- **New plan** replaces the current plan with a fresh Driver List. The app asks for confirmation if the current plan is not already the default empty plan.
- **Export** downloads the plan as a JSON file.
- **Import race** loads a JSON plan and replaces the current plan after confirmation. Keep exported files as backups.
