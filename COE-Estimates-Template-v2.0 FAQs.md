# AG Estimation Template - Version 2.0.4 - FAQs

## FOR ARCHITECTS

### 1. Where do I define the RFP Name, Client Name, etc.?

Open the **"Estimation Support Settings"** section and you will see configuration options where you can define these. It will be updated automatically in a pre-defined format.

### 2. It does not allow inserting a row. How do I add a row?

Yes, the sheets are protected to ensure sanity of formulae. It allows adding Tasks and Activities using provided command buttons. Use **Add Before**, **Add After** or **Add Group** to add tasks, activities or task groups.

### 3. How to delete a row?

Use the provided **Remove** button to remove the currently selected row.

### 4. It only supports two levels of grouping. I need three or more levels.

For the sake of consistency across estimates, it allows only two collapsible levels of grouping. Yet it supports a logical non-collapsable third level called a **Task group**. A task group can be added above any task using **Ctrl+Shift+G**. A task group is intelligent to assume all tasks, till the next task group or end of section, under it. This affects the summation of the task group effort.

### 5. It does not allow copy/paste of rows. How do I move one row elsewhere?

Since the sheet is protected for the discussed reasons, it does not allow copy/paste of rows. But it gives an easy way to move tasks, activities and even task groups. Use **Move Up** or **Move Down** command buttons to move rows up or down. This means activities can be moved into another task and even into another phase. Task groups can also move up or down and therefore be parent of a different set of tasks.

### 6. I want to add a new section / phase?

This supports only **6 phases**. You can rename them as required. However, if you really need a 7th, you need to use a different template.

### 7. It does not allow adding effort details for a task. Where do I put effort estimates?

Effort estimates can be added only to an **activity**. A task is always a collection of activities. At minimum there will be one activity in one task.

### 8. Certain rows do not get numbered automatically. Is this by design?

Yes, sections and Task groups are not numbered automatically for various reasons and should be typed in manually as required. For all other rows, numbers are generated and updated (on move, inserts, deletion) automatically.

### 9. What does each column mean and what am I supposed to write where?

**Number:** Semi-editable area showing the section, task group, task and/or activity number. Numbers of only section and task group rows can be edited.

**Tasks:** Editable area defining section name, task group name, task name or activity name, as the case may be. An activity can optionally have bullets for scope.

**RFP Mapping:** Mapping with the requirement document (if any) can be defined here.

**Unit:** Defines the unit of activity estimation.

**Name:** Define a unit name here, e.g., Screen, Test Case, Report, % of X, etc.

**#:** Define the number that represents the unit. If the number is a % value, still define it as a number. Add % in formula, if required elsewhere.

**x N:** Define how many cycles/sets of Unit × Number are required. Generally required only in few cases. E.g., 3 Staging Releases where 5% of Dev time is required every time, or 5 Screens to be tested on 7 Browsers.

**Complexity %:** Three columns to define the complexity mix of the number defined in the '#' column. E.g., if 20 Use Cases are defined, it's possible that we assume 25% as High, 50% as Medium and remaining 25% as Low.

**Effort (PDs):** Calculated and worked-up effort estimate in PDs. This is NON-EDITABLE. This column lets you define any out-of-scope activities related to a specific task, and relevant assumptions related to a specific activity.

### 10. Where do I put in effort estimates?

Open the columns group using the **+** symbol under the "W" column. The following columns become visible where you can work out estimates:

**PDs / 1 Unit:** Define how many PDs it would take to complete 1 Medium Complexity Unit of activity.

Example — If Unit was "Use Case", # was "20", Complexity Mix was H: 25%, M: 50%, L: 25%:

```
M: 50% of 20 = 10    →  10 X 1   = 10 PDs
H: 25% of 20 = 5     →  5 X 1.5  = 7.5 PDs
L: 25% of 20 = 5     →  5 X .75  = 3.75 PDs
                       Total     = 21 PDs
```

**Calculated:** Shows calculated effort based on given unit and unit-effort details. NON-EDITABLE.

**(+/-):** Basic calculation is done automatically; however for real judgement you can ADD or SUBTRACT any figure here.
- E.g., `-2` makes final effort 19 PDs instead of 21 PDs.
- E.g., `4` makes final effort 25 PDs instead of 21 PDs.

This gives finer control on estimation which otherwise you would have in an unprotected / no-formula sheet.

**Extras:** Shows additionally added effort based on choices made for rows. NON-EDITABLE. This effort is added on the +/- adjusted (calculated) effort.

### 11. I define effort for Medium complexity activity. How is effort for High and Low complexity calculated?

This is configurable under **"Estimation Support Settings -> Complexity Impact"** section. Default values assume 50% more effort for a high complexity activity compared to medium, and 25% less effort when it is low complexity. Generally you would not change it, but it is available for change.

### 12. What Extras are available to add to estimates?

Open the **"Choices and Notes"** section on the extreme left using "<--" or "+" under the "F" column. It shows:

**Add Buffer:** Gives three choices — Low, Medium and High. Selecting any adds a certain % of buffer in the final effort shown. Calculated effort will not be impacted. This value is added on final effort (including any Extras effort). These Low/Medium/High % values are configurable under **"Estimation Support Settings -> Buffer Types"**.

**Extras:** Shows choices like Unit Testing, Unknowns, etc. These names and associated % values are configurable under **"Estimation Support Settings - Extras"**. This effort is added on top of calculated effort which might have reduced using a -N value.

### 13. There are a few more columns in Choices and Notes section. What are these?

**Mark as Optional:** At times we need to include certain tasks not part of the given requirements but advisable to have. Such "seemingly-out-of-scope-but-recommended-to-have" tasks can be added and marked as optional by choosing "Yes". This ensures we cover everything, while Sales can make informed judgements without breaking overall sanity of the estimation/WBS. Sales has a top-level "Optionals: Include/Exclude" choice which includes or excludes all optionally marked activities.

**Exclude:** To exclude a specific optional / non-optional activity, choose 'Yes' for this column and it will be marked as excluded. All excluded rows *do not* get added in total effort, schedule or cost.

**Notes:** Comes in handy while iterating/reviewing the estimate; allows writing any sort of notes for the in-progress version.

### 14. At times, it shows some colored lines on the extreme left — what do these mean?

- **Red:** Either there is an error on this line, or the activity is excluded. Check error details on the extreme right column.
- **Orange:** Activity is marked as optional.
- **Blue:** "Buffer" is added.
- **Magenta:** "Extras" is added.
- **Yellow:** Some notes / review comments exist on this line.

### 15. Calculated effort shows less/more than expected. I have not added any extras or buffer. Why?

There is a **"Sales Call Scale"** on top which lets Sales increase/reduce effort per activity level all at once. Ensure that the selection is set to **"No Change"**. Thereafter there should not be any seemingly incorrect effort.

### 16. I have to calculate some effort based on total development effort. How do I do that?

There are special names that can be used in your own formulae, all written in the **"Estimation Support Settings"** section. There are special names such as **"As Dev Effort %"**, which can be used in the "Unit Name" column, and "#" column can define the "%" value (as number). This will automatically put the effort as #% of Development Effort.

---

## FOR PRESALES / MMs

### 17. I want to configure automated scheduling. How do I do that?

Automated scheduling works based on three factors:
1. **Role-wise distribution / phase:** Define a % value for each role. Not all roles will be involved in each phase. This is a generic, average figure.
2. **Role-wise resource count / phase:** Define the number of resources per phase for each role. This is again an average value.
3. **Start next phase after %:** Brings in parallelism by defining when to start the next phase in relation to the previous phase's completion %. E.g., start the design phase after 75% of the requirement phase is done.

By optimizing these values, automated scheduling can be configured better. **Note:** It does not do fully-optimized parallel execution / resource loading. Use it to get a tentative idea of the end date. Manual scheduling will always give better visibility of the end date.

### 18. I have done manual scheduling, but Project Management effort is not updated per new schedule duration. Why?

Project Management Activity is generally added in the **Others** section with **"As Duration %"** unit name and "#" as the project manager's expected allocation % number. This takes the defined "Start Date" and "End Date" on the "Schedule" sheet into consideration to get the project duration (net working days between the two dates). If any of the above is not done, this will not calculate well. Fix the missing piece and it will work.

### 19. I want to update rates for correct cost calculation. Where do I do that?

Open the **"Price and Basic Scheduling"** section and look for **"Role wise Rates"** where you can update these rates. Updating these updates all costing automatically.

### 20. It is showing currency as USD only. How do I change currency?

The **"Estimation Support Settings"** section has a **"Currency"** dropdown to choose currency.

### 21. I want to take the WBS summary into the final proposal document. How?

For WBS Summary, go to the **"Functional Breakdown Summary"** section and refresh the list. This shows all task groups and tasks with cumulative effort and cost across all phases. This can be directly copied/pasted into the final proposal.

### 22. I want to take the full WBS into the final proposal document. How?

If you copy/paste as is, you'd need to do formatting since there are several interspersed thin and empty rows. To simplify and preserve formatting, it provides an **image copy** option. Two modes are available: **Full** and **Compact**, which pick different sets of columns. This copies the entire WBS as one single image. For proposals, the **Compact** view is generally suitable (you may need to paste over a few pages and crop-show only relevant areas).

---

## FOR SALES

### 23. I want to squeeze the effort to bare minimum. How?

Effort generally has some buffer built in, either explicitly (buffer column) or otherwise. To remove buffer, set the **Sales Call scale to "Minimize"**. This applies the reduction across all tasks on a predefined % set by the estimator, keeping complexity in mind. To increase effort to the maximum possible, set the scale to **"Maximize"** which increases it to the maximum justifiable level.

### 24. I want to increase / decrease effort by a specified %. Can this be done?

Yes, however technical justification beyond the defined minimum/maximum % might not be feasible. Choose **"Increase by:"** or **"Decrease by:"** on the "Sales Call" scale and define the required % value next to it. It applies changes all over, including the automated schedule. **Note:** Manual schedule and Project Management effort (if added as Duration %) will remain as is, since that is a manual activity.

### 25. I want to exclude all optionals to keep tasks to bare minimum. How?

Look at the left area in the WBS. Are there any **Orange** lines? If yes, there are optionally marked items. Set the top-level **"Optionals"** choice to **"Exclude"** and it will remove the effort for optional tasks. Whenever this changes, all effort, costing and schedule are updated. **Note:** Manual schedule will have no impact of this change and will need to be redone.

---

## FOR ALL

### 26. I am looking for something else, not mentioned here. Where to look?

Please send a mail to **vikas.burman@nagarro.com** and it will be addressed.