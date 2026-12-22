# Report template

Write in plain English. Keep the ten rows in this order. Fill every row.

## Check and Launch mode

```
## Engineering Toolkit check: <product name>

<One or two sentences: the direct answer to what the user asked, for example "Not ready yet, three things can hurt your customers.">

Mode: <Check | Launch>   Stage: <idea | private prototype | testers | about to launch | public | taking money>
What it is: <one line>
Users and data: <roles; what is stored; payments yes or no and provider>
What I looked at: <files or folders read, commands run; what I could not see>
I assumed: <only if you had to assume something>

| #  | Area                    | Applies?            | Status                      | In one line |
|----|-------------------------|---------------------|-----------------------------|-------------|
| 1  | Authentication          | Yes / Later / No    | OK / Gap / Risk / Unknown   | ...         |
| 2  | Authorization           |                     |                             |             |
| 3  | Security                |                     |                             |             |
| 4  | Bot protection          |                     |                             |             |
| 5  | Edge cases              |                     |                             |             |
| 6  | Payment handling        |                     |                             |             |
| 7  | Performance             |                     |                             |             |
| 8  | Testing                 |                     |                             |             |
| 9  | CI/CD                   |                     |                             |             |
| 10 | Monitoring and rollback |                     |                             |             |

For "No" rows, Status is "Not needed" and the one line gives the reason.
For "Later" rows, the one line gives the trigger.
Add one line under the table saying what Risk, Gap and Unknown mean.

### Do these first
(up to three actions, not areas; two may be in the same area)
1. <highest harm action>: why it matters for this product, in one or two plain sentences.
2. ...
3. ...

### Details
Risk items, full block:
**<Area> (<five word plain meaning>): Risk**
- What I found: <evidence with file:line>
- Why it matters here: <an example from this product>
- What to do: <the smallest fix that meets the minimum bar>
- Say this to fix it: "<a prompt the user can paste>"

Gap and Unknown items. Three or fewer of them: two or three lines each.
**<Area> (<plain meaning>): Gap** <what is missing>. <what to do>. Say: "<prompt>"
**<Area> (<plain meaning>): Unknown** <what could not be seen>. Check: <which service's dashboard
and what to look for; say if the menu name is from memory>.
More than three of them: one line each, no prompt, then "Ask me to expand any of these."
**<Area> (<plain meaning>): Gap** <what is missing and the one thing to do>.

### What is already good
<OK items with their evidence, briefly>

### Questions for you
<up to three, only those whose answers change the plan>

### Limits of this check
<what was read versus run; what needs the owner; not a legal, compliance or penetration test sign off where relevant>

<Last line: offer the first fix and wait for a yes.>
```

## Plan mode

No statuses, no "What is already good", no fixes, no closing offer. Use only the sections in the
block below. Keep most table cells to one or two lines. The cells for areas that carry money or private data may
run to four. Aim for about 600 words in all.

```
## Engineering Toolkit plan: <product name>

Mode: Plan   Stage: idea
What it is: <one line>
Users and data: <roles; what will be stored; payments yes or no>
I assumed: <assumptions, each one the user can correct>

| #  | Area | Applies?         | Add to your plan |
|----|------|------------------|------------------|
| 1  | Authentication (<plain meaning>) | Yes / Later / No | <one or two lines, using this product's own roles and actions> |
| ...all ten rows...

### Decide these first
<the three areas where a wrong start is expensive to change later, usually authorization, payments
and where data is stored, each with why in one sentence>

### Start with this
"<one prompt the user can paste to their AI tool that asks it to write the product plan with these
ten rows included, before any code>"

### Questions for you
<up to three>

### Limits
<nothing was built or tested; examples of providers are examples, not recommendations>
```

## Build mode

Build the feature. Then report only the areas the feature touched, with the same status words and
evidence, and list the rest in one line as "not touched by this change".
