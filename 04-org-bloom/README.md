# How-To #4: from a CSV manager list to an org bloom

Turn a plain list of people and their managers into an organization you can measure and draw. **Level 1:** Tableau rebuilds the hierarchy from the list itself, with eight self-joins and a pivot, then counts team size, direct reports and layers for any leader, plus the six numbers that describe the org's shape. **Level 2 (advanced):** every person becomes a dot in a radial picture, the org bloom, and a click on a leader redraws it around their part of the org. Every step is a join, a pivot, a calculation or a click in Tableau. There is no SQL, no Tableau Prep and no extension.

[![The finished page on Tableau Public](images/finished.jpg)](https://public.tableau.com/app/profile/thialp/viz/FromaCSVManagerListtoanOrgBloomSpansandLayersinTableauArcadiaHow-To/Level2Drawtheorgbloom)

**[▶ Try it live on Tableau Public](https://public.tableau.com/app/profile/thialp/viz/FromaCSVManagerListtoanOrgBloomSpansandLayersinTableauArcadiaHow-To/Level2Drawtheorgbloom)**

## ⬇️ Download

**[Download everything (org-bloom-files.zip)](https://github.com/thialp/tableau-how-to/raw/main/04-org-bloom/org-bloom-files.zip)**, under 1 MB: `org_roster.csv`, one row per person at Arcadia Systems on Jun 30, 2026 (41,943 rows). This lesson has no images to install: the bloom is drawn with Tableau's own marks.

## Get started

1. Unzip the file.
2. Open a new Tableau workbook and connect to `org_roster.csv` (**Connect > To a File > Text file**).
3. Follow the steps.

## The steps

- **In Tableau:** download the workbook from [Tableau Public](https://public.tableau.com/app/profile/thialp/viz/FromaCSVManagerListtoanOrgBloomSpansandLayersinTableauArcadiaHow-To/Level2Drawtheorgbloom) (the download icon under the viz) and open its tabs **Step 1** to **Step 16**. Each sheet's caption, on its left, has that step's instructions and every formula to paste.
- **On this page:** the same 16 steps, with the reasons behind them, are in the **[step-by-step guide](GUIDE.md)**.
- **Level 1** (Steps 1–10, about an hour) is for everyone. **Level 2** (Steps 11–16, about an hour) is advanced: do Level 1 first.

The live page opens on Level 2, the bloom. Its **Level 1 ›** button goes to the hierarchy page, and **‹ Level 2 · the bloom** comes back.

## Use it on your own data

Any file with one row per person, a person id and a manager id works. Rename your columns to `person_id` and `manager_id` and the steps run as written. If your organization is deeper than eight layers, add one more self-join per extra layer. The [guide](GUIDE.md#use-it-on-your-own-data) has the details.

---

Arcadia Systems is a fictional company; all data is synthetic. The bloom's geometry and palette follow the page [What shape is your org?](https://claude.ai/artifact/EZgCYSJxabMmDqcga5B4DQ), which draws the same file in the browser. Built by Thiago Alpoin · [LinkedIn](https://www.linkedin.com/in/thiagoalpoin) · MIT License.
