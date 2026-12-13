# How-To #4: from a CSV manager list to an org bloom

Turn a plain list of people and their managers into an organization you can measure and draw. In **Level 1**, Tableau rebuilds the hierarchy from the list itself: who sits above whom, how deep each person is, how big each leader's team is, and the numbers that describe the shape of the org (people, leaders, layers, the usual span, managers with very wide or very narrow teams). In **Level 2**, every person becomes a dot in a radial picture, the org bloom, and a click on a leader redraws it around their part of the org. Every step is a join, a pivot, a calculation or a click in Tableau. There is no SQL, no Tableau Prep and no extension.

**[Open the workbook on Tableau Public](https://public.tableau.com/app/profile/thialp/viz/FromaCSVManagerListtoanOrgBloomSpansandLayersinTableauArcadiaHow-To/Level2Drawtheorgbloom)** (downloads are on: the download button gives you the finished workbook with every step sheet).

![The finished Level 2 page: the org bloom of 41,943 dots with the center panel and dots per ring](images/finished.jpg)

**Same data, two tools.** This lesson uses the same `org_roster.csv` as the page [What shape is your org?](https://claude.ai/artifact/EZgCYSJxabMmDqcga5B4DQ), which computes the shape in the browser. Here you build the same numbers, and the same bloom, in Tableau.

**Who it's for.** **Level 1 is for everyone**, including people opening Tableau for the first time: section 0.4 explains the moves you'll repeat, and every step says exactly where to click. **Level 2 is advanced**: do Level 1 first, because Level 2 draws on its fields.

**What you need:** Tableau Desktop or Tableau Public (the free app), version 2022.3 or later. Plan on about **an hour for Level 1** (Steps 1–10) and **an hour for Level 2** (Steps 11–16).

**How the lesson works.** Each step ends with something you can see or click. Problems show up first and get fixed in the next step: in Step 1 the hierarchy stops after two levels, and Step 2 fixes it; in Step 6 a count by manager finds only direct reports, and the same step fixes it; in Step 12 the outer rings pile up into lines, and Step 13 spreads them. The downloadable workbook has a sheet per step, named **Step 1 · First Join** to **Step 16 · Reset**; each sheet's caption (on its left) holds that step's instructions and every formula to paste. Steps that happen on the Data Source page have a sheet too, so their instructions sit in a caption like the rest.

**What you'll learn**

| Steps | Technique | Used for |
|---|---|---|
| 1–2 | Joining a table to itself, eight times | Each person's chain of managers up to the CEO |
| 3–4 | Counting and joining fields that may be empty (`ISNULL`, `IFNULL`) | Each person's depth, and their path from the CEO |
| 5 | Pivoting columns into rows | One row per person per leader above them |
| 6 | `COUNTD`, and a first level of detail (LOD) expression | Team size for any leader, with the leader's name |
| 7–8 | Counting at one distance, the deepest distance | Direct reports and layers below each leader |
| 9 | Nested LOD expressions, a parameter as a filter | The six numbers that describe the org's shape |
| 10 | A parameter action | Click a leader and the numbers follow |
| 11 | Table calculations (`INDEX`, `SIZE`, Compute Using) | Each person's slice of the circle |
| 12–13 | Sine and cosine, a fixed scatter from the id | Rings, and crowded rings spread into bands |
| 14 | Colors by value, sizes, tooltips, a title from a field | The bloom look |
| 15–16 | A parameter action on a table-calculation sheet, the deselect trick | Click a leader to re-root, one click back |

Arcadia Systems is a fictional company. All data is synthetic.

---

## Contents

- [0. Get ready](#0-get-ready)
- [Part 1: Level 1, turn a person/manager list into a hierarchy](#part-1-level-1-turn-a-personmanager-list-into-a-hierarchy)
   - [Step 1: each person sees their manager's manager](#step-1-each-person-sees-their-managers-manager)
   - [Step 2: every chain reaches the CEO](#step-2-every-chain-reaches-the-ceo)
   - [Step 3: each person knows their depth](#step-3-each-person-knows-their-depth)
   - [Step 4: each person carries a path from the CEO](#step-4-each-person-carries-a-path-from-the-ceo)
   - [Step 5: one row per person per leader](#step-5-one-row-per-person-per-leader)
   - [Step 6: team size for any leader](#step-6-team-size-for-any-leader)
   - [Step 7: direct reports for each leader](#step-7-direct-reports-for-each-leader)
   - [Step 8: layers below each leader](#step-8-layers-below-each-leader)
   - [Step 9: the shape of the org](#step-9-the-shape-of-the-org)
   - [Step 10: any leader's shape](#step-10-any-leaders-shape)
- [Part 2: Level 2, draw the org bloom](#part-2-level-2-draw-the-org-bloom)
   - [Step 11: every person gets a slice of the circle](#step-11-every-person-gets-a-slice-of-the-circle)
   - [Step 12: each layer is a ring](#step-12-each-layer-is-a-ring)
   - [Step 13: deep rings spread out](#step-13-deep-rings-spread-out)
   - [Step 14: the bloom look](#step-14-the-bloom-look)
   - [Step 15: click a leader to re-root](#step-15-click-a-leader-to-re-root)
   - [Step 16: one click back to the whole company](#step-16-one-click-back-to-the-whole-company)
- [Use it on your own data](#use-it-on-your-own-data)
- [Checks](#checks)
- [Why it works this way](#why-it-works-this-way)

---

## 0. Get ready

### 0.1 Download the file

Download **[org-bloom-files.zip](https://github.com/thialp/tableau-how-to/raw/main/04-org-bloom/org-bloom-files.zip)** from [this lesson's folder on GitHub](https://github.com/thialp/tableau-how-to/tree/main/04-org-bloom) and unzip it (double-click it on a Mac; on Windows right-click > **Extract All**). You get `org_roster.csv`: one row per person at Arcadia Systems on Jun 30, 2026, 41,943 rows. The columns are described at the end of this page.

The file holds three kinds of people in `worker_type`: 30,005 employees, 11,929 contractors and 9 executive officers. The officers are in the file so every manager id points to a real row and the tree has one top, the CEO. **Every count in this lesson leaves the officers out**, as on every Arcadia dashboard.

### 0.2 Connect the data

1. Open Tableau. On the start page, under **Connect > To a File**, click **Text file**, and pick `org_roster.csv`.
2. Tableau shows the Data Source page. Above the preview of the rows it says **8 fields 41943 rows**.
3. At the bottom left, click **Sheet 1**, then **File > Save As**, and name it `Org bloom.twbx` (Tableau Public saves to your profile instead; that's fine).

**You should see** the **Data pane** on the left of Sheet 1, with the eight columns, such as `Person Id` and `Manager Id`, plus `org_roster.csv (Count)` at the bottom.

### 0.3 One helper field

```
// People
COUNTD([person_id])
```

`COUNTD` counts **distinct** values: each person id once, however many rows carry it. In Step 5 the file grows to one row per person per leader, and a plain count would count people several times. `COUNTD` keeps counting people. Section 0.4 shows how to create it.

### 0.4 The moves you'll repeat

**Make a calculated field.** Every formula box in this guide starts with a `//` line: that's the field's name.

1. Top menu **Analysis > Create Calculated Field**.
2. In the box at the top of the window (it says "Calculation1"), type the name from the `//` line, for example `People`.
3. Click in the big box below, delete anything there, and paste the formula: everything after the `//` line. (Pasting the `//` line too is harmless: Tableau treats it as a comment.)
4. Check the message at the bottom: **The calculation is valid.** If it says something else, a name is misspelled: field names in square brackets must match exactly, capitals, spaces and brackets included, for example `[manager_id (M1)]`.
5. Click **OK**. The new field appears in the Data pane.

To change a calculation later, right-click it in the Data pane > **Edit**.

**Make a parameter.** A parameter is a value you can change on the page, like a setting.

1. In the Data pane, click the small arrow (▾) at the top right, next to the search box, and pick **Create Parameter**.
2. Type the **Name**, choose the **Data type**, and set the **Current value**.
3. Click **OK**. Parameters show at the bottom of the Data pane, under **Parameters**.

**Put a field on a shelf or the Marks card.** Drag the field from the Data pane and drop it on the target: **Columns** and **Rows** are the long shelves at the top of the sheet; **Filters** is the box on the left; the **Marks card** below it has squares named **Color**, **Size**, **Label**, **Text**, **Detail** and **Tooltip**. The dropdown at the top of the Marks card (it starts as **Automatic**) sets the mark type: **Bar**, **Text** and so on.

**Filter to some values.** Drag the field to **Filters**. A window opens with a list of the field's values: tick the ones to keep, then **OK**. For a True/False field, keep **True**. To leave out a single value, such as **Null** (Tableau's word for "empty"), tick **Exclude** at the top right of the list, tick the value, **OK**.

**Open the physical layer.** On the Data Source page, the table sits in a box at the top (the canvas). Double-click the box: it opens, showing the tables it's made of. Joins live here. When you're done, click the **×** at the top right of the opened area.

**Join a table.** In the physical layer, drag `org_roster.csv` from the left panel (under **Files**) onto the canvas, to the right of the last table. Tableau draws two circles between the tables and opens the **Join** window: pick the join type at the top (this lesson always uses **Left**), and under it pick one field from each table that must be equal. Close the window with the red dot at its top left (on Windows, click anywhere outside it).

**Rename a table.** In the physical layer, click the small arrow (▾) on the table's box > **Rename**, and type the new name. Name each copy right after you add it: Tableau names the copy's fields after it, for example `manager_id (M1)`.

**What a level of detail (LOD) expression does.** Most calculations work row by row, or across the marks on a sheet. An LOD expression computes a value for a group you name, and hands it to every row of that group, whatever is on the sheet. `{FIXED [Leader] : MAX([x])}` means "for each leader, the largest `x` among that leader's rows". Steps 6 and 9 use it to carry a value from one row to the rows that need it.

**Add a parameter action.** Top menu **Dashboard > Actions**. Click **Add Action** > **Change Parameter**. A window opens: give it a name, tick the source sheet, pick what triggers it (**Select** means a click), pick the **Target Parameter** and the **Source Field** whose value it writes. Click **OK**, then **OK** again to close the list of actions.

---

## Part 1: Level 1, turn a person/manager list into a hierarchy

The file says only one thing about the structure: each person's direct manager. The goal of Level 1 is everything else: each person's full chain of managers, each leader's whole team, and the shape of the organization, with every number checked against the values in this guide.

### Step 1: each person sees their manager's manager

**Why.** A row knows its manager's id, but not that manager's manager. The manager is also a row in the same file, so joining the file to itself, on "my manager id = your person id", brings the manager's row next to each person, and with it the manager's own manager id.

**Do.**

1. Click the **Data Source** tab (bottom left) and open the physical layer: double-click the `org_roster.csv` box.
2. Drag `org_roster.csv` from **Files** onto the canvas, to the right of the first box. The **Join** window opens.
3. At the top of the window, click **Left**: every person stays, even the CEO, who has no manager.
4. Under it, on the left side pick `Manager Id`; on the right side pick `Person Id (Org Roster.Csv1)`, the copy's person id. Close the window.
5. Rename the new box (▾ > **Rename**) to **M1**. "M1" means "the manager, one level up".
6. Above the preview it now says **16 fields 41943 rows**: twice the columns, the same rows.
7. Go to **Sheet 1**, rename its tab **Step 1 · First Join**.
8. Drag `Person Id`, then `Manager Id`, then `manager_id (M1)` to **Rows**. Change the mark type to **Text** and drag `People` onto **Text**: each row shows 1, one person.
9. Drag `Person Id` to **Filters** > **Wildcard** tab > **Contains**: type `BW00054321`, **OK**. This keeps one contractor in Product Engineering.

How to read the row: `manager_id` is this person's manager; `manager_id (M1)` is the manager id **on the manager's row**, so the manager's manager.

**You should see** one row: `BW00054321` · `W102708` · `W102934`. W102708 is Yasmin Botha, Manager, Software Engineering, and W102934 is Sizwe Fourie, Senior Manager, Software Engineering.

**Try it.** This contractor has eight managers above them, and the row shows two. One join climbs one level. Step 2 climbs the rest.

---

### Step 2: every chain reaches the CEO

**Why.** Each new copy climbs one more level: M2 is M1's manager, M3 is M2's manager, and so on. Arcadia's deepest person has eight managers above them, so eight copies reach the top for everyone.

**Do.**

1. On the Data Source page, in the physical layer, drag `org_roster.csv` in again, to the right of **M1**. Join **Left**, on `Manager Id (M1)` = the new copy's `Person Id`. Rename the copy **M2**.
2. Do the same for M3 to M8, each one joined to the copy before it. In the Join window the fields show with capitals, such as `Manager Id (M1)`; in the Data pane and in formulas they read `manager_id (M1)`. It's the same field:

    | New copy | Left side of the join | Right side |
    |---|---|---|
    | M2 | `Manager Id (M1)` | the new copy's `Person Id` |
    | M3 | `Manager Id (M2)` | the new copy's `Person Id` |
    | M4 | `Manager Id (M3)` | the new copy's `Person Id` |
    | M5 | `Manager Id (M4)` | the new copy's `Person Id` |
    | M6 | `Manager Id (M5)` | the new copy's `Person Id` |
    | M7 | `Manager Id (M6)` | the new copy's `Person Id` |
    | M8 | `Manager Id (M7)` | the new copy's `Person Id` |

3. Above the preview it now says **72 fields 41943 rows**: nine tables of eight columns, and still one row per person.
4. Right-click the **Step 1 · First Join** tab > **Duplicate**, and rename the copy **Step 2 · Chain**. The filter on `BW00054321` comes with it.
5. Drag `manager_id (M2)` to `manager_id (M7)` to **Rows**, in order, after `manager_id (M1)`.

Your physical layer is now a chain of nine boxes:

```text
org_roster.csv
└─ M1   (manager_id = person_id)
   └─ M2   (manager_id (M1) = person_id)
      └─ M3   (manager_id (M2) = person_id)
         └─ M4 … M8   (each on the copy before it)
```

**You should see** one row with nine ids: `BW00054321` · `W102708` · `W102934` · `W131955` · `W102202` · `W102190` · `W100010` · `W100002` · `W100001`. The last one, W100001, is Grace Ramsey, the Chief Executive Officer.

**Try it.** Remove the filter. People higher up have shorter chains: their row fills in from the left and ends in **Null**, because there's no one above the CEO. The joins are **Left** joins for exactly this reason: an inner join would drop everyone whose chain is shorter than eight.

---

### Step 3: each person knows their depth

**Why.** Depth is the number of managers above a person: 0 for the CEO, 8 for the deepest people. It's the number of non-empty manager columns in the person's row.

**Do.**

```
// Depth
IIF(ISNULL([manager_id]), 0, 1)
+ IIF(ISNULL([manager_id (M1)]), 0, 1)
+ IIF(ISNULL([manager_id (M2)]), 0, 1)
+ IIF(ISNULL([manager_id (M3)]), 0, 1)
+ IIF(ISNULL([manager_id (M4)]), 0, 1)
+ IIF(ISNULL([manager_id (M5)]), 0, 1)
+ IIF(ISNULL([manager_id (M6)]), 0, 1)
+ IIF(ISNULL([manager_id (M7)]), 0, 1)
```

How to read it: `ISNULL` asks "is this empty?"; `IIF` gives 0 if it is and 1 if not. Adding the eight answers counts the managers above the person.

1. New worksheet **Step 3 · Depth**. Create `Depth`.
2. Right-click `Depth` in the Data pane > **Convert to Dimension**. A whole-number dimension is discrete: each depth becomes its own column instead of a number axis. Drag it to **Columns**.
3. Drag `People` to **Rows**, and drag `People` again onto **Label** on the Marks card.

**You should see** nine bars:

| Depth | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| People | 1 | 8 | 20 | 269 | 2,028 | 6,512 | 13,156 | 14,101 | 5,848 |

Together they make 41,943, every row.

**Try it.** Depth 0 is one person: the CEO. Depth 1 is the eight other executive officers. Most people sit six or seven levels down.

---

### Step 4: each person carries a path from the CEO

**Why.** A path is the chain written from the top down, ids joined by "/": `W100001/W100002/…/BW00054321`. Sorted alphabetically, paths put every person right after their manager, like an outline. Level 2 uses this order to place each person on the circle.

**Do.**

```
// Path
IFNULL([manager_id (M7)] + "/", "")
+ IFNULL([manager_id (M6)] + "/", "")
+ IFNULL([manager_id (M5)] + "/", "")
+ IFNULL([manager_id (M4)] + "/", "")
+ IFNULL([manager_id (M3)] + "/", "")
+ IFNULL([manager_id (M2)] + "/", "")
+ IFNULL([manager_id (M1)] + "/", "")
+ IFNULL([manager_id] + "/", "")
+ [person_id]
```

How to read it: the highest manager comes first. Adding text to an empty value gives an empty value, so `[manager_id (M7)] + "/"` is Null for anyone without an eighth manager; `IFNULL(…, "")` turns that Null into nothing at all, and the path starts at the first manager the person has.

1. New worksheet **Step 4 · Path**. Create `Path`.
2. Drag `Path` to **Rows**. Tableau sorts it alphabetically. Change the mark type to **Text** and drag `People` onto **Text**.

**You should see** the first rows as:

```text
W100001
W100001/W100002
W100001/W100002/W100010
W100001/W100002/W100010/W100014
W100001/W100002/W100010/W100014/W100016
```

The CEO, then the Chief Technology Officer, then a Senior Vice President under them, and so on down: each person is followed by their own team before the next colleague appears.

**Try it.** Drag `Path` to **Filters** > **Wildcard** > **Contains**: `W100010`. The status bar at the bottom left of the window says **13,249 rows**: Isaac Holland (W100010, Senior Vice President, Software Engineering) and the 13,248 people below him. A path holds a person's whole chain, so "contains" finds a whole team.

---

### Step 5: one row per person per leader

**Why.** To count a leader's whole team, you need the leader's id in one column, on a row for every person below them. Right now the leaders sit across nine columns. A **pivot** turns those columns into rows: each person gets one row per leader above them, with a second column saying which column the leader came from, so how far up they are. One more copy of the file, **Self**, adds each person as their own "leader" at distance 0: Level 2 needs exactly one row per person, and those rows give it.

**Do.**

1. On the Data Source page, in the physical layer, drag `org_roster.csv` in once more, to the right of `org_roster.csv` (the first box, not M8). Join **Left** on `Person Id` = the new copy's `Person Id`. Rename it **Self**. The preview says **80 fields 41943 rows**.
2. In the preview, the nine `person_id` columns are far apart. Put them side by side: click the gear-shaped **Settings** menu at the top right of the preview > **Sort fields: A to Z ascending**.
3. Scroll the preview right (drag the scroll bar under it) until you see `person_id (M1)` to `person_id (M8)` and `person_id (Self)` next to each other.
4. Click the header of `person_id (M1)`, then hold **Shift** and click the header of `person_id (Self)`. Nine columns are selected.
5. Right-click one of the selected headers > **Pivot**.

**You should see** two new columns, **Pivot Field Names** and **Pivot Field Values**, and above the preview **73 fields 377487 rows**: 41,943 people × 9.

Now name what the pivot made:

```
// Leader
[Pivot Field Values]
```

```
// Distance
CASE [Pivot Field Names]
WHEN "person_id (Self)" THEN 0
WHEN "person_id (M1)" THEN 1
WHEN "person_id (M2)" THEN 2
WHEN "person_id (M3)" THEN 3
WHEN "person_id (M4)" THEN 4
WHEN "person_id (M5)" THEN 5
WHEN "person_id (M6)" THEN 6
WHEN "person_id (M7)" THEN 7
WHEN "person_id (M8)" THEN 8
END
```

```
// Leader Rows
COUNT([Leader])
```

`Leader` is the id of someone at or above the person. `Distance` is how many levels up that leader sits: 0 is the person themselves, 1 their manager. Keeping only `Distance` 0 leaves exactly one row per person, the Self row. `COUNT` counts values that aren't empty.

1. New worksheet **Step 5 · Pivot**. Create the three fields. Right-click `Distance` > **Convert to Dimension**, as you did with `Depth`.
2. Change the mark type to **Text**. Drag `Leader Rows` onto **Text**, then drag `People` onto **Text** too.

**You should see** **307,897** leader rows and **41,943** people.

**Try it.** 377,487 rows minus 307,897 leaves 69,590 rows whose leader is empty: someone at depth 3 has nothing in M4 to M8. Those rows match no leader, so they never change a count. And `People` still says 41,943, because `COUNTD` counts each person once however many rows they have. Check **Step 3 · Depth**: its bars haven't moved.

---

### Step 6: team size for any leader

**Why.** A leader's team is everyone who has that leader at distance 1 or more. Counting by `manager_id` would find only the people one level down.

**Do.**

1. New worksheet **Step 6 · Team Size**. Drag `Manager Id` to **Rows** and `People` onto **Text**. Find W100001: it shows **8**. Those are only Grace Ramsey's direct reports, and all eight are executive officers.
2. Now count with the pivoted rows:

```
// Team Size
COUNTD(IF [Distance] >= 1 AND [worker_type] <> "Executive officer" THEN [person_id] END)
```

```
// Leader Name
{FIXED [Leader] : MAX(IF [Distance] = 0 THEN [name] END)}
```

How to read them: `Team Size` counts each person, once, on every row where this leader sits one or more levels above them, leaving the officers out. `Leader Name` looks at the one row where the leader is themselves (distance 0), takes the name from it, and hands it to all of that leader's rows (an LOD expression, section 0.4). Names are filled in only for people who lead someone.

3. Replace `Manager Id` on Rows with `Leader`, then add `Leader Name`. Replace `People` on Text with `Team Size`.
4. Drag `Leader` to **Filters** > tick **Exclude** > tick **Null**, **OK**.
5. Drag `Team Size` to **Filters** > **At least** 1, **OK**: only people who lead someone stay.
6. Right-click the `Leader` pill on **Rows** > **Sort**. Under **Sort By** pick **Field**, **Descending**, and the field `Team Size`. Close the window.

**You should see** 3,505 leaders (the status bar at the bottom left says **3,505 rows**), starting with:

| Leader | Leader Name | Team Size |
|---|---|---|
| W100001 | Grace Ramsey | 41,934 |
| W100002 | Marcus Carter | 19,134 |
| W100010 | Isaac Holland | 13,248 |
| W100004 | Isaac Porter | 8,270 |
| W100005 | Tyler Mercer | 6,325 |

41,934 is everyone in the company except the nine officers.

**Try it.** Isaac Holland's 13,248 is the same number you found in Step 4 with the path filter, minus himself. Two different routes, one answer.

---

### Step 7: direct reports for each leader

**Why.** A leader's direct reports, their **span**, are the people at distance 1. Very wide spans can stretch a manager; very narrow ones can mean an extra layer.

**Do.**

```
// Direct Reports
COUNTD(IF [Distance] = 1 AND [worker_type] <> "Executive officer" THEN [person_id] END)
```

1. Duplicate **Step 6 · Team Size** (right-click its tab > **Duplicate**), rename it **Step 7 · Span**.
2. Drag `Direct Reports` from the Data pane and drop it on the numbers in the view. Tableau makes a column per number: `Measure Names` goes to **Columns** and the numbers to **Text**, as `Measure Values`.
3. Right-click the `Leader` pill > **Sort** > Sort By **Field**, **Descending**, `Direct Reports`.

**You should see** Caio Quintero (W134344, Manager, Software Engineering) at the top with **121** direct reports, then Isabela Lozano and Caio Barbosa with 65 each.

**Try it.** Find Grace Ramsey: 41,934 people in her team, **0** direct reports. Her eight direct reports are the other officers, and officers are left out of every count. Her team reaches her through them.

---

### Step 8: layers below each leader

**Why.** Layers below is the longest chain under a leader: the largest distance among their rows.

**Do.**

```
// Layers Below
MAX([Distance])
```

1. Duplicate **Step 7 · Span**, rename it **Step 8 · Layers**.
2. Drag `Layers Below` and drop it on the numbers in the view: a third column appears.
3. Right-click the `Leader` pill > **Sort** > Sort By **Field**, **Descending**, `Team Size`, so the biggest teams come first again. Step 10 uses this list.

**You should see** Grace Ramsey with **8** layers below her, Marcus Carter with 7, Isaac Holland with 6. Front-line managers show 1.

**Try it.** Scroll to Caio Quintero (W134344): a team of 121, 121 direct reports and 1 layer below. One manager, 121 people, no one in between.

---

### Step 9: the shape of the org

**Why.** The shape of an organization is six numbers: how many people, how many leaders, how many layers, the usual span (the median), how many managers have 15 or more direct reports, and how many have exactly one. To compute them for one leader's organization, keep only that leader's rows: then each person below appears exactly once, with their distance from that leader, and the leader appears once, at distance 0. A parameter holds the leader; Step 10 lets a click change it.

**Do.**

1. Create a parameter: **Name** `p_Leader`, **Data type** String, **Current value** `W100001` (the CEO, so the whole company).
2. Create the fields:

```
// In Org
[Leader] = [p_Leader]
```

```
// Span
{FIXED [Leader] : COUNTD(IF [Distance] = 1 AND [worker_type] <> "Executive officer" THEN [person_id] END)}
```

```
// Person Span
{FIXED [person_id] : MAX(IF [Distance] = 0 THEN [Span] END)}
```

```
// Org Leaders
COUNTD(IF [Distance] >= 1 THEN [manager_id] END)
```

```
// Median Span
MEDIAN(IF [Person Span] > 0 THEN [Person Span] END)
```

```
// Managers 15 Plus
COUNTD(IF [Person Span] >= 15 THEN [person_id] END)
```

```
// Managers With One
COUNTD(IF [Person Span] = 1 THEN [person_id] END)
```

How to read them:

- `Span` is `Direct Reports` fixed to each leader: every row of a leader carries that leader's span.
- `Person Span` moves it to the person: on the row where a person is their own leader (distance 0), `Span` is their own span; the LOD hands it to all of that person's rows. Now any row of a person says how many direct reports **the person** has, whichever leader the row belongs to.
- `Org Leaders` counts the managers of the people below the leader: everyone who manages someone in this organization, the leader included.
- The last three read `Person Span` on rows where each person appears once.

3. New worksheet **Step 9 · Shape**. Drag `In Org` to **Filters**, keep **True**.
4. Change the mark type to **Text**. Drag `Team Size` onto **Text**. Then drop `Org Leaders` on the number in the view, as in Step 7, and the same for `Layers Below`, `Median Span`, `Managers 15 Plus` and `Managers With One`, in that order. Six columns, one number each.
5. Drag `Leader Name` onto **Detail**. It has one value here (the In Org filter keeps one leader), and Step 10 puts it in the title.

**You should see**

| Team Size | Org Leaders | Layers Below | Median Span | Managers 15 Plus | Managers With One |
|---|---|---|---|---|---|
| 41,934 | 3,505 | 8 | 10 | 666 | 7 |

The same six numbers as the page What shape is your org? and the dashboard Who Leads Where.

**Try it.** Type `W100004` into the parameter (right-click `p_Leader` > **Show Parameter**, then type it in the box). The numbers become Isaac Porter's organization, the Chief Revenue Officer: 8,270 people, 914 leaders, 7 layers, a median span of 9, 4 managers with 15 or more, and **7 with one**: all seven of the company's one-report managers are under the Chief Revenue Officer. Type `W100001` again before moving on.

---

### Step 10: any leader's shape

**Why.** Typing ids is slow. A click on a leader in the list can write that leader into `p_Leader`, and the six numbers follow.

**Do.**

1. Create a dashboard: the **New Dashboard** icon at the bottom (the second of the three icons right of the tabs). Name its tab **Level 1 · Turn a person/manager list into a hierarchy**. Under **Size**, pick **Fixed size**, 1400 × 850.
2. Drag **Step 8 · Layers** (the leader list) onto the dashboard, then **Step 9 · Shape** above it.
3. **Dashboard > Actions > Add Action > Change Parameter**:

    | Name | Source sheet | Run action on | Target parameter | Source field | Clearing the selection will |
    |---|---|---|---|---|---|
    | Pick a leader | Step 8 · Layers | Select | p_Leader | Leader | Set value to `W100001` |

4. Make a title for **Step 9 · Shape** that says whose organization it is: double-click its title, delete the text, click **Insert > Leader Name**, and type `'s organization` after it.

**You should see** "Grace Ramsey's organization" over the six numbers, and the leader list below.

**Try it.** Click Marcus Carter: 19,134 · 1,340 · 7 · 13 · 493 · 0. His technology organization has wider teams than the company as a whole (a median of 13 against 10). Click Isaac Porter: 8,270 · 914 · 7 · 9 · 4 · 7. Click the same row again, or an empty spot: the numbers go back to Grace Ramsey's whole company.

Level 1 is done: a hierarchy rebuilt from one column, and the shape of any part of it, one click away.

---

## Part 2: Level 2, draw the org bloom

In the org bloom, every person is a dot. The CEO sits at the center, each ring is one layer further down, and each leader's whole team fills one slice of the circle, right behind them. In Level 2 you place 41,943 dots with three ideas: an order (the path from Step 4), a slice for each person (its width is their team), and a ring for each layer. Then a click on any leader redraws the bloom around their part of the org.

Level 2 uses the data source and the fields from Level 1, so do Level 1 first.

**Table calculations, in one page.** Every field so far was computed from the rows: row by row, or per group with an LOD expression. A **table calculation** works on the marks already on the sheet, in an order you choose, and Level 2 needs two of them:

- `INDEX()` numbers the marks: 1, 2, 3, … in the order you choose.
- `SIZE()` is the number of marks in that order: here, the number of dots.

The order is set per pill, not in the formula: right-click a pill that holds a table calculation > **Edit Table Calculation**. A window opens:

1. Under **Compute Using**, pick **Specific Dimensions**.
2. In the list below it, tick `Path` and only `Path`. The marks are numbered along Path, in alphabetical order, which is tree order (Step 4).
3. If the window has a **Nested Calculations** box at the top, the formula uses another table calculation inside it: open the box, pick each calculation it lists in turn, and set it the same way.
4. Close the window (the × at its top right).

The pill gets a small triangle (Δ): it holds a table calculation. Every dimension that isn't ticked splits the marks into separate groups, and `INDEX()` restarts at 1 in each group. That's why, on the bloom sheets, `Path` is the only dimension with more than one value: every other field goes on as an **Attribute**, a single value per mark that doesn't split anything. (A dimension with one value, such as `zzTrue` in Step 15, makes one group and changes nothing.) Right-click its pill > **Attribute**, and the pill says `ATTR(…)`. A dimension dropped on **Tooltip** becomes an Attribute by itself.

### Step 11: every person gets a slice of the circle

**Why.** Walk the people in path order and give each one a slice of the circle as wide as their team, themselves included. A leader's team comes right after them in path order (Step 4), so their slice holds exactly the slices of everyone below them. Each dot sits in the middle of its own slice. The angle needs three things: the person's place in path order (`INDEX()`), the number of people drawn (`SIZE()`), and the person's team size counting themselves.

That team size is not Step 6's `Team Size`. Step 6 leaves out the nine executive officers, because they aren't counted in any number. The bloom draws everyone, officers included: the CEO's eight direct reports are officers, and without their dots ring 2 would hang from nothing. So the bloom's size counts every row, the leader included. For the CEO it is **41,943**, against Step 6's 41,934: the difference is Grace Ramsey herself and her eight officers.

**Do.**

1. Create a parameter: **Name** `p_Root`, **Data type** String, **Current value** `W100001`. It holds the person at the center of the bloom. Step 15 lets a click change it.
2. Create the fields:

```
// In Bloom
[Leader] = [p_Root]
```

```
// Team With Self
{FIXED [Leader] : COUNTD([person_id])}
```

```
// Person Size
{FIXED [person_id] : MAX(IF [Distance] = 0 THEN [Team With Self] END)}
```

```
// Angle
2 * PI() * (INDEX() - 1 + MIN([Person Size]) / 2) / SIZE()
```

How to read them:

- `In Bloom` is Step 9's `In Org` again, for the bloom: keeping only the root's rows leaves one row per person in their organization, with `Distance` saying how far below the root that person is. With the CEO as root, that's every person once, and Grace Ramsey's own row (distance 0) is her Self row.
- `Team With Self` counts everyone on a leader's rows: the leader (distance 0) and everyone below, officers included.
- `Person Size` moves it to the person, the way `Person Span` did in Step 9: on any row of a person, it says how big **that person's** team is, themselves included. A person with no reports gets 1.
- `Angle` is in radians, 0 to 2π (a full circle is 2π, about 6.28). `INDEX() - 1` is where the person's slice starts, and adding half their size puts the dot in the middle of the slice. `MIN()` is there because a table calculation can only use aggregated values; with one row per mark, `MIN` is just the value.

3. New worksheet **Step 11 · Slices**. Drag `In Bloom` to **Filters**, keep **True**.
4. Change the mark type to **Circle**. Drag `Path` onto **Detail**.
5. Drag `Angle` to **Columns**. Right-click the `Angle` pill > **Edit Table Calculation** > **Specific Dimensions**, tick only `Path`, close the window.
6. Drag `Distance` to **Rows**. Right-click its pill > **Measure** > **Minimum**: it becomes `MIN(Distance)`, a number on an axis, and stops splitting the marks. Right-click the axis on the left > **Edit Axis** > tick **Reversed**, close: the CEO goes to the top.

**You should see** the bloom cut open and laid flat: 41,943 dots (the status bar says **41,943 marks**), one row of dots per layer, the CEO alone at the top, each leader above the people they lead. Hover a dot to read its `Angle`:

| Person | Person Size | Angle (radians) | Angle (degrees) | Share of the circle |
|---|---|---|---|---|
| Grace Ramsey, Chief Executive Officer | 41,943 | 3.1416 | 180.0 | 100% |
| Marcus Carter, Chief Technology Officer | 19,135 | 1.4334 | 82.1 | 45.6% |
| Ava Carter, Chief Product Officer | 2,642 | 3.0645 | 175.6 | 6.3% |
| Isaac Porter, Chief Revenue Officer | 8,271 | 3.8819 | 222.4 | 19.7% |
| Tyler Mercer, Chief Operating Officer | 6,326 | 4.9753 | 285.1 | 15.1% |
| Jordan Reed, Chief Financial Officer | 1,644 | 5.5722 | 319.3 | 3.9% |
| Isaac Barnes, Chief Marketing Officer | 1,328 | 5.7948 | 332.0 | 3.2% |
| Grace Ellis, Chief People Officer | 1,515 | 6.0078 | 344.2 | 3.6% |
| Grace Warren, General Counsel | 1,081 | 6.2022 | 355.4 | 2.6% |

Marcus Carter's technology organization takes almost half the circle. The CEO's slice is the whole circle, so her dot sits at its middle, π; at the center of the bloom her angle won't matter.

**Try it.** Drag `Distance` from the Data pane onto **Color**. It lands as a dimension, the marks split into nine groups, and `INDEX()` restarts in each: every row of dots squeezes to the left. Undo (**Edit > Undo**). Then drop `Distance` on **Color** again, right-click that pill > **Attribute**: the angles stay put, and each layer gets its own color.

---

### Step 12: each layer is a ring

**Why.** An angle and a distance from the center place a dot. The distance comes from the layer: the root at the center, the deepest layer on the outer edge. The artifact's formula leaves a small hole around the center and makes the rings slightly closer together toward the outside, where the dots are: radius = 0.09 + 0.91 × (layer ÷ deepest layer)^0.9, as a share of the outer radius. Then sine and cosine turn the angle and radius into X and Y, with 0 at 12 o'clock and the angles going clockwise.

**Do.**

```
// Root Layers
{FIXED [Leader] : MAX([Distance])}
```

```
// Radius
IF [Distance] = 0 THEN 0
ELSE 0.09 + 0.91 * POWER([Distance] / [Root Layers], 0.9)
END
```

```
// X
SIN([Angle]) * MIN([Radius])
```

```
// Y
COS([Angle]) * MIN([Radius])
```

How to read them: on the bloom's rows every row has the root as its leader, so `Root Layers` is the number of layers below the root: 8 for the CEO: Step 8's `Layers Below`, carried to every row. `POWER(a, 0.9)` raises a to the power 0.9. `X` and `Y` hold the `Angle` table calculation inside them, so each needs the nested setting.

1. New worksheet **Step 12 · Rings**. Drag `In Bloom` to **Filters**, keep **True**. Mark type **Circle**, `Path` onto **Detail**.
2. Drag `X` to **Columns** and `Y` to **Rows**.
3. Right-click the `X` pill > **Edit Table Calculation**. In **Nested Calculations** pick `X`: **Specific Dimensions**, tick only `Path`. Then pick `Angle` in the same box: **Specific Dimensions**, only `Path`. Close the window. Do the same for the `Y` pill.
4. Make both axes the same: right-click the bottom axis > **Edit Axis** > **Range: Fixed**, **Fixed start** -1.05, **Fixed end** 1.05, close. Do the same for the left axis.

**You should see** eight rings of dots around the CEO, Marcus Carter's slice on the right from 12 o'clock to past 5. The ring radii:

| Ring (layer) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| Radius | 0 | 0.2300 | 0.3513 | 0.4664 | 0.5777 | 0.6861 | 0.7924 | 0.8970 | 1.0000 |
| Dots | 1 | 8 | 20 | 269 | 2,028 | 6,512 | 13,156 | 14,101 | 5,848 |

Hover Marcus Carter's dot on the first ring: `X` 0.2279, `Y` 0.0315. The sheet isn't square, so the circles look like ovals here; on the dashboard (Step 15) the bloom sits in a square and the rings are round.

**Try it.** Look at rings 4 to 8. They hold 41,645 of the 41,943 people, and on a thin line the dots pile on top of each other: ring 7 is 14,101 dots on one circle. The outer rings read as solid lines, and a team of 50 looks the same as a team of 5. Step 13 fixes it.

---

### Step 13: deep rings spread out

**Why.** A crowded ring spreads its dots across the band between it and the ring inside it, from 22% of the way out to the ring itself. Each person's place in the band comes from a fixed number made from their id, so it's the same on every redraw. The artifact's rule decides which rings spread: more than 60 dots, and either layer 4 or deeper or more than 400 dots. The angles don't change, so every team keeps its slice.

**Do.**

```
// Ring Dots
{FIXED [Leader], [Distance] : COUNTD([person_id])}
```

```
// Previous Radius
IF [Distance] <= 1 THEN 0
ELSE 0.09 + 0.91 * POWER(([Distance] - 1) / [Root Layers], 0.9)
END
```

```
// Scatter
INT(RIGHT([person_id], 6)) * 0.6180339887 - FLOOR(INT(RIGHT([person_id], 6)) * 0.6180339887)
```

```
// Spread Radius
IF ([Distance] >= 4 OR [Ring Dots] > 400) AND [Ring Dots] > 60
THEN [Previous Radius] + ([Radius] - [Previous Radius]) * (0.22 + 0.78 * SQRT([Scatter]))
ELSE [Radius]
END
```

```
// Bloom X
SIN([Angle]) * MIN([Spread Radius])
```

```
// Bloom Y
COS([Angle]) * MIN([Spread Radius])
```

How to read them:

- `Ring Dots` counts the people on each ring of the root's bloom: FIXED by leader **and** distance.
- `Previous Radius` is the radius of the ring just inside (0 inside ring 1).
- `Scatter` is a number from 0 to 1 made from the last six digits of the id: multiply by 0.618… (from the golden ratio) and keep only the part after the decimal point. Ids next to each other land far apart, so the dots of one team spread evenly across the band.
- `Spread Radius` keeps the plain radius for quiet rings and spreads the crowded ones. `SQRT` puts more dots toward the outside of the band, where there is more room.

1. Duplicate **Step 12 · Rings**, rename it **Step 13 · Spread**.
2. Drag `Bloom X` from the Data pane and drop it on the `X` pill on **Columns**: it replaces it. Drop `Bloom Y` on the `Y` pill.
3. Set both table calculations as in Step 12: for each pill, **Edit Table Calculation**, then in **Nested Calculations** set `Bloom X` (or `Bloom Y`) and `Angle` to **Specific Dimensions**, only `Path`.
4. Set the two axes to **Fixed**, -1.05 to 1.05, as in Step 12.

**You should see** rings 0 to 3 as before and rings 4 to 8 as wide bands of dots, each band ending at its ring's radius:

| Ring | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|
| Dots | 2,028 | 6,512 | 13,156 | 14,101 | 5,848 |
| Band (Spread Radius) | 0.4926 to 0.5776 | 0.6026 to 0.6861 | 0.7104 to 0.7924 | 0.8157 to 0.8970 | 0.9201 to 1.0000 |

Ring 3 has 269 dots: more than 60, but fewer than 400 and shallower than layer 4, so it stays a thin ring.

**Try it.** In the Data pane, drag `Spread Radius` onto **Tooltip** and hover a dot on the outer band: its value sits between 0.92 and 1. The contractor from Step 1, BW00054321, has a `Scatter` of 0.2243 and a `Spread Radius` of 0.9577. A team now reads as a patch whose width is its size.

---

### Step 14: the bloom look

**Why.** The artifact's palette: a mist background, dots from deep moss near the center to pale sage on the outer ring, and the root in the artifact's highlight gold, so the center is easy to find after a click. The ring colors here are fixed, one eighth of the way per ring; the artifact spreads them over however many rings the picture has. Dots shrink ring by ring, and the tooltip names the person and their team.

**Do.**

```
// Ring
IF [Distance] = 0 THEN "Center" ELSE "Ring " + STR([Distance]) END
```

```
// Dot Size
CASE [Distance]
WHEN 0 THEN 4.5
WHEN 1 THEN 3.2
WHEN 2 THEN 2.6
WHEN 3 THEN 2
WHEN 4 THEN 1.5
WHEN 5 THEN 1.15
WHEN 6 THEN 1
ELSE 0.95
END
```

```
// Dot Name
IFNULL([name], [person_id])
```

```
// Team Below
{FIXED [Leader] : COUNTD(IF [Distance] >= 1 AND [worker_type] <> "Executive officer" THEN [person_id] END)}
```

```
// Person Team
{FIXED [person_id] : MAX(IF [Distance] = 0 THEN [Team Below] END)}
```

`Team Below` is Step 6's `Team Size` as a value on every row of a leader, and `Person Team` moves it to the person, as `Person Size` did. Names are filled only for leaders (Step 6), so `Dot Name` shows the id for everyone else.

1. Duplicate **Step 13 · Spread**, rename it **Step 14 · Bloom Look**.
2. Drag `Ring` onto **Color**, then right-click that pill > **Attribute**. Click **Color** > **Edit Colors**. For each value under **Select Data Item**, double-click it: a color picker opens. On Windows, type the hex code in its **HTML** box. On a Mac, the system Colors window opens: pick its sliders tab, choose **RGB Sliders** in the list, and type the hex code in the **Hex Color #** box. Close the picker and go to the next value:

    | Value | Center | Ring 1 | Ring 2 | Ring 3 | Ring 4 | Ring 5 | Ring 6 | Ring 7 | Ring 8 |
    |---|---|---|---|---|---|---|---|---|---|
    | Color | #C9951A | #396149 | #456C55 | #517860 | #5D846B | #698F76 | #759B82 | #81A68D | #8DB298 |

    The rings run from #2D553E (moss) toward #8DB298 (sage), one eighth of the way per ring, as in the artifact.

3. Drag `Dot Size` onto **Size** (it lands as `SUM(Dot Size)`; with one row per mark, any aggregation is the value). Click **Size** and move the slider to about a quarter of the way.
4. Click **Color** > **Opacity** 90%, **Border** None.
5. Drag `Dot Name`, `title`, `Person Team` and `Person Span` onto **Tooltip**. Click **Tooltip** and replace the text with:

    ```text
    <ATTR(Dot Name)>
    <ATTR(title)>
    Team <SUM(Person Team)> · <SUM(Person Span)> direct reports
    ```

    Use **Insert** in the tooltip window to place each field; the exact pill names may differ (`AGG`, `MIN`, `SUM`), and any of them works. Untick **Include command buttons**.
6. Background: top menu **Format > Shading**. In the panel on the left, **Sheet** tab > **Worksheet** > pick the color #EDF1EC. Close the panel.
7. Hide the axes: right-click the bottom axis > untick **Show Header**, and the same for the left axis.
8. Title: drag `Leader Name` onto **Detail**, right-click it > **Attribute**. Double-click the title, delete the text, **Insert > ATTR(Leader Name)**, and type `'s organization` after it.

**You should see** "Grace Ramsey's organization" over a green bloom on mist: a gold dot at the center, eight large dots on ring 1, and paler, smaller dots toward the edge. Hover the center: three lines, "Grace Ramsey", "Chief Executive Officer" and "Team 41,934 · 0 direct reports", the numbers from Steps 6 and 7. Hover Marcus Carter: Team 19,134 · 2 direct reports. Hover a contractor: their id, an empty title line and Team 0.

**Try it.** Move the **Size** slider all the way right, then back. Smaller dots show the team patches; bigger ones show the rings as solid color. Pick what reads best on your screen.

---

### Step 15: click a leader to re-root

**Why.** `p_Root` already decides the center: type `W100002` into it and the bloom is Marcus Carter's organization, with `Distance` measured from him, his layers in `Root Layers` and his ring counts in `Ring Dots`. Every field from Steps 11 to 14 follows, because each one reads the root's rows. A click only has to write the right id into `p_Root`:

- a click on a leader makes them the new center;
- a click on the center goes up one level, to the root's own manager (the CEO stays the CEO);
- a click on someone with no reports keeps the current root, so no click ends on a single dot.

**Do.**

```
// Next Root
IF [Distance] = 0 THEN IFNULL([manager_id], [person_id])
ELSEIF [Person Size] > 1 THEN [person_id]
ELSE [p_Root]
END
```

```
// zzTrue
TRUE
```

```
// zzFalse
FALSE
```

How to read it: on the bloom's rows, distance 0 is the root, so the center's `Next Root` is its manager (`IFNULL` keeps the CEO, who has none). Anyone else with a team, `Person Size` above 1, points to themselves. Everyone else points to the current root, which changes nothing.

1. Duplicate **Step 14 · Bloom Look**, rename it **Step 15 · Re-root**.
2. Drag `Next Root` onto **Detail**, right-click it > **Attribute**.
3. Drag `zzTrue` and `zzFalse` onto **Detail** (as dimensions; each has one value, so they don't split the marks).
4. Create a dashboard: **New Dashboard** icon at the bottom. Name its tab **Level 2 · Draw the org bloom**. **Size** > **Fixed size**, 1400 × 850.
5. Drag **Step 15 · Re-root** onto the dashboard. Click the zone's ▾ menu (top right of the zone) > **Floating**. Then, in the **Layout** tab on the left, set **Position** to x 0, y 0 and **Size** to w 818, h 850. The title takes about 30 pixels, so the plot under it is about 818 × 819: a square, and the rings are round.
6. Tableau adds legends for `Ring` and `Dot Size`. Click each legend, then the × at its top right (**Remove from Dashboard**).
7. **Dashboard > Actions > Add Action > Change Parameter**:

    | Name | Source sheet | Run action on | Target parameter | Source field | Aggregation | Clearing the selection will |
    |---|---|---|---|---|---|---|
    | Re-root | Step 15 · Re-root | Select | p_Root | Next Root | Attribute | Keep current value |

8. The deselect trick, so a clicked dot doesn't stay highlighted and the center can be clicked again. **Add Action > Filter**:
    - **Source Sheets:** pick the dashboard **Level 2 · Draw the org bloom** in the dropdown, then tick Step 15 · Re-root only; **Run action on:** Select
    - **Target Sheets:** the same dashboard, Step 15 · Re-root only
    - **Clearing the selection will:** Show all values
    - **Filter:** Selected Fields, then the pair **zzTrue** (source) → **zzFalse** (target)

    Each click asks for rows where TRUE equals FALSE. There are none, so the selection drops at once, and because the action clears to "Show all values", no dot disappears.

**You should see** Grace Ramsey's bloom on the dashboard. Click Marcus Carter (the large dot on ring 1 at about 3 o'clock): the title says "Marcus Carter's organization", he sits gold at the center, and the bloom redraws with **19,135 dots** (his team of 19,134 and himself) on **7 rings**.

| Root | Dots | Root Layers | Dots per ring, 1 to the last |
|---|---|---|---|
| Grace Ramsey (W100001) | 41,943 | 8 | 8 · 20 · 269 · 2,028 · 6,512 · 13,156 · 14,101 · 5,848 |
| Marcus Carter (W100002) | 19,135 | 7 | 2 · 16 · 110 · 904 · 5,145 · 8,729 · 4,228 |
| Isaac Holland (W100010) | 13,249 | 6 | 12 · 66 · 523 · 2,474 · 5,945 · 4,228 |
| Isaac Porter (W100004) | 8,271 | 7 | 2 · 10 · 64 · 433 · 2,523 · 3,618 · 1,620 |
| Caio Quintero (W134344) | 122 | 1 | 121 |

**Try it.**

| Do | The bloom |
|---|---|
| From Marcus Carter's bloom, click the larger of his two direct reports on ring 1 | Isaac Holland, 13,249 dots on 6 rings. Ring 3 has 523 dots, more than 400, so it spreads too |
| Click the gold center | Up one level: Marcus Carter again |
| Click the center again | Grace Ramsey's whole company |
| Click a small dot on the outer edge | Nothing changes: a person with no team keeps the root |
| On the **Step 15 · Re-root** sheet, right-click `p_Root` in the Data pane > **Show Parameter**, type `W134344`, then go back to the dashboard | Caio Quintero: 122 dots, his 121 direct reports in one ring around him |

---

### Step 16: one click back to the whole company

**Why.** A dashboard opens in the state it was saved in. Save it while it shows Isaac Porter's org, and every visitor starts there, with no hint that the rest of the company exists. A Reset button writes `W100001` into `p_Root`. Click it before you save.

**Do.**

```
// Reset Root
"W100001"
```

```
// Reset Label
"Back to the whole company"
```

1. New worksheet **Step 16 · Reset**. Mark type **Text**. Drag `Reset Label` onto **Text**, and `Reset Root`, `zzTrue` and `zzFalse` onto **Detail**.
2. Put **Step 16 · Reset** on the dashboard right of the bloom: ▾ > **Floating**, **Position** x 834, y 16, **Size** w 300, h 44. Right-click its title > **Hide Title**.
3. **Dashboard > Actions > Add Action > Change Parameter**: name **Reset**, source sheet **Step 16 · Reset**, **Select**, target `p_Root`, source field `Reset Root`, **Keep current value**.
4. Add the deselect trick for **Step 16 · Reset**, as in Step 15: a **Filter** action from **Step 16 · Reset** to **Step 16 · Reset**, **Show all values**, zzTrue → zzFalse.

**You should see** "Back to the whole company" next to the bloom.

**Try it.**

| Do | The bloom |
|---|---|
| Click Isaac Porter, then Reset | Isaac Porter's 8,271 dots, then the whole company's 41,943 |
| Click Reset twice | The second click works too: nothing stays highlighted |

Click Reset before you save.

Level 2 is done: one list of people and managers, drawn as an organization you walk through with a click.

---

## Use it on your own data

Any file with one row per person, a person id and a manager id works. Rename your columns to `person_id` and `manager_id`, and the column with leaders' names to `name` (or edit the formulas). Then check one thing: how deep your organization goes. After Step 2, if `manager_id (M8)` has any value that isn't Null, someone has more than eight managers above them: add an M9 copy, and add M9 to `Depth`, `Path`, the pivot and `Distance`. If your file has no worker type, delete the `[worker_type] <> "Executive officer"` part of each formula. Ids are compared as text, so `0012` and `12` are different people.

For Level 2, put your top person's id in `p_Root` and in `Reset Root`. `Scatter` reads the last six characters of the id as a number: if your ids end in letters, use any whole number per person instead (an employee number, for example). If your organization is deeper than eight layers, the extra rings get `Dot Size` 0.95; add a color for each new `Ring` value. The ring colors are fixed per ring, so a root with fewer layers stops short of the palest sage. A file with several top people (nobody above them) draws one bloom per top person: pick one as the root.

## Checks

| Check | Value |
|---|---|
| Rows in `org_roster.csv` | 41,943 (30,005 employees, 11,929 contractors, 9 executive officers) |
| After the eight joins (Step 2) | 72 fields, 41,943 rows |
| After the Self join (Step 5) | 80 fields, 41,943 rows |
| After the pivot (Step 5) | 73 fields, 377,487 rows; 307,897 with a leader |
| People per depth 0 to 8 (Step 3) | 1 · 8 · 20 · 269 · 2,028 · 6,512 · 13,156 · 14,101 · 5,848 |
| Leaders (Step 6) | 3,505 |
| CEO's team (Step 6) | 41,934 |
| Widest span (Step 7) | 121, Caio Quintero |
| Whole company (Step 9) | 41,934 · 3,505 · 8 · 10 · 666 · 7 |
| Marcus Carter, CTO (Step 10) | 19,134 · 1,340 · 7 · 13 · 493 · 0 |
| Isaac Porter, CRO (Steps 9 and 10) | 8,270 · 914 · 7 · 9 · 4 · 7 |
| CEO's bloom size, officers included (Step 11) | 41,943 dots |
| Marcus Carter's angle (Step 11) | 1.4334 radians, 82.1°, 45.6% of the circle |
| Rings that spread (Step 13) | 4 to 8, 41,645 dots |
| Marcus Carter as root (Step 15) | 19,135 dots, 7 rings |
| Isaac Holland as root (Step 15) | 13,249 dots, 6 rings |
| Isaac Porter as root (Steps 15 and 16) | 8,271 dots, 7 rings |

## Why it works this way

- **Left joins keep everyone.** An inner join keeps only rows that find a match; a person with five managers finds no M6 and would vanish. A left join keeps them, with Null in the empty columns.
- **Every count of people uses `COUNTD`.** After the pivot each person has nine rows. Counting distinct ids keeps the joins and the pivot from inflating a number.
- **The empty pivot rows are harmless.** A row with an empty leader matches no leader, so no team, span or layer count sees it. They don't need a filter.
- **Self in the pivot.** It gives every person a row of their own (distance 0). `Leader Name` reads names from it, `Person Span` reads spans from it, and Level 2 draws one dot per person from it.
- **`FIXED` LOD expressions run before dimension filters.** `Span` and `Person Span` are computed for every leader and person first; the `In Org` filter, a dimension filter, keeps one leader's rows afterwards without changing them. That's why the six numbers are right for any leader, and why `In Org` must not be a context filter: a context filter runs first and would compute `Span` only inside one leader's rows.
- **Path order is tree order.** "/" sorts before every letter and digit, and no id is the start of another, so sorting paths puts each person right before everyone below them. That's what makes each leader's team one unbroken run of `INDEX()` values, and one unbroken slice of the circle. Siblings sort by id, so the bloom has the artifact's shape, but its dots are not in exactly the same places.
- **On the bloom sheets, `Path` is the only dimension with more than one value.** A table calculation restarts in every group that the other dimensions make. Attributes, measures, filters and the one-value `zzTrue`/`zzFalse` don't make new groups, so the 41,943 dots stay one sequence.
- **The bloom counts officers; the numbers don't.** `Team With Self` and `Person Size` count every row, so the slices add up to the whole circle. `Team Size`, `Team Below` and every Level 1 number leave the officers out, as on every Arcadia dashboard.
- **Re-rooting is a dimension filter.** The LOD expressions are already computed for every leader; `In Bloom` picks which leader's rows are drawn, and `Distance`, `Root Layers` and `Ring Dots` on those rows are measured from that leader. Only the table calculations (the angles and positions) run again. Keep `In Bloom` a normal filter: as a context filter it would run before the LODs, and `Person Size` would lose each person's own row.
- **Leaders are counted from `manager_id`.** "Someone who manages someone" includes the CEO, whose only direct reports are officers. Her span is 0, so the median span runs over the other 3,504 managers.

---

## Files in this folder

| Path | What it is |
|---|---|
| `org-bloom-files.zip` | Everything you need: `org_roster.csv` |
| `data/org_roster.csv` | The data on its own, to preview on GitHub |
| `images/finished.jpg` | The finished Level 2 page |
| `GUIDE.md` | This guide |

The CSV is the same file as the page What shape is your org?. How it was made from the Arcadia warehouse is in the warehouse repository (`org_shape/export_roster.py`); you don't need it for the lesson.

### The data, column by column

| Column | Example | Notes |
|---|---|---|
| `person_id` | W102708 | One row per person; contractors' ids start with BW |
| `manager_id` | W102934 | The person's direct manager; empty only for the CEO |
| `worker_type` | Employee | Employee, Contractor or Executive officer |
| `function` | Technology | 8 functions, plus Executive for the officers |
| `department` | Product Engineering | |
| `country` | ZA | Two-letter country code |
| `name` | Yasmin Botha | Filled only for people who lead someone (3,505 rows) |
| `title` | Manager, Software Engineering | Filled only for people who lead someone |

Arcadia Systems is fictional and every name is synthetic. Twelve contractors with no manager on Jun 30, 2026 are not in the file.
