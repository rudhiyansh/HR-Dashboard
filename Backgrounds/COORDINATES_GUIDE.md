# Project 4 — Exact `(X, Y, Width, Height)` Size & Position Guide (No-Text Light Canvases)

> **Step 0 (Must Do First in Power BI):**  
> **Format Page ➔ Canvas settings ➔ Type: `Custom` ➔ Width: `1920 px`, Height: `1080 px`**.  
> **Canvas background:** Browse image from `Canvases_LightPro_NoText\` ➔ Image fit: **`Fit`** ➔ Transparency: **`0%`**.

---

## 1. Shared Elements (Same Coordinates on All 5 Pages)

| Element | Visual / Object Type | X | Y | Width | Height | Notes |
|---|---|---|---|---|---|---|
| **Brand Logo / Title** | Image / Text Box | `16` | `16` | `194` | `58` | Top-left sidebar space |
| **Nav 1 (Workforce)** | Blank Button | `16` | `104` | `194` | `44` | Button Text ON, Align Left, Left Pad `48px` |
| **Nav 2 (Attrition)** | Blank Button | `16` | `160` | `194` | `44` | Page Navigation ➔ Page 2 |
| **Nav 3 (Compensation)** | Blank Button | `16` | `216` | `194` | `44` | Page Navigation ➔ Page 3 |
| **Nav 4 (Performance)** | Blank Button | `16` | `272` | `194` | `44` | Page Navigation ➔ Page 4 |
| **Nav 5 (Exec Summary)** | Blank Button | `16` | `328` | `194` | `44` | Page Navigation ➔ Page 5 |
| **Sidebar Mid Card** | Text Box / Toggle | `26` | `430` | `174` | `100` | Fits inside mid sidebar box |
| **Sidebar Bottom Card** | Text Box / Card | `26` | `944` | `174` | `104` | Fits inside bottom sidebar box |
| **Page Title & Subtitle** | Text Box | `260` | `22` | `1320` | `52` | Header left area |
| **Filters Panel Button** | Blank Button | `1604` | `29` | `162` | `38` | Text ON (White), Bookmark: `Show_Filters` |
| **Reset All Button** | Blank Button | `1778` | `29` | `102` | `38` | Text ON (Dark), Bookmark: `Reset_Filters` |
| **KPI Card 1 (Violet)** | `Card (new)` | `256` | `108` | `375` | `110` | Background OFF, Border OFF, Label ON |
| **KPI Card 2 (Emerald)** | `Card (new)` | `674` | `108` | `375` | `110` | `Active Employees` + `[SVG Active Ring]` |
| **KPI Card 3 (Rose)** | `Card (new)` | `1092` | `108` | `375` | `110` | Background OFF, Border OFF |
| **KPI Card 4 (Cyan)** | `Card (new)` | `1510` | `108` | `375` | `110` | Background OFF, Border OFF |
| **Bottom Insights Bar** | Text Box / Smart Narrative | `262` | `1012` | `1620` | `44` | Fits inside bottom ribbon |

---

## 2. Page-by-Page Chart Bento Grid (`Title = ON`, `Background = OFF`)

*(Row 2 charts sit from `Y=248` to `Y=598` (`H=350`) so the visual Title + Subtitle naturally align above the hairline divider at `Y=298`! Row 3 visuals sit at `Y=634, H=344`.)*

### Page 1: Workforce Overview (`P4_Page1_Workforce_Canvas_NoText.png`)
| Visual Slot | Visual Type | X | Y | Width | Height |
|---|---|---|---|---|---|
| **Row 2 Left** | Azure / Bubble Map (India 12 Cities) | `258` | `248` | `572` | `350` |
| **Map Pill Switcher** *(Optional)* | Field Parameter Slicer (Tile) | `590` | `252` | `240` | `36` |
| **Row 2 Middle** | 100% Stacked Bar Chart (Gender by Dept) | `878` | `248` | `522` | `350` |
| **Row 2 Right** | Line / Area Chart (Hiring Velocity) | `1448` | `248` | `436` | `350` |
| **Row 3 Full Width** | Matrix Visual (Dept Scorecard + SVGs) | `258` | `634` | `1626` | `344` |

### Page 2: Attrition & Retention (`P4_Page2_Attrition_Canvas_NoText.png`)
| Visual Slot | Visual Type | X | Y | Width | Height |
|---|---|---|---|---|---|
| **Row 2 Left** | Azure / Bubble Map (City Attrition Heatmap) | `258` | `248` | `552` | `350` |
| **Row 2 Middle** | Line & Clustered Column (Seniority Exits) | `858` | `248` | `542` | `350` |
| **Row 2 Right** | Clustered Bar Chart (Exit Drivers) | `1448` | `248` | `436` | `350` |
| **Row 3 Full Width** | Matrix Visual (Attrition Radar + Risk Pills) | `258` | `634` | `1626` | `344` |

### Page 3: Compensation & CTC (`P4_Page3_Compensation_Canvas_NoText.png`)
| Visual Slot | Visual Type | X | Y | Width | Height |
|---|---|---|---|---|---|
| **Row 2 Left** | 100% Stacked Bar Chart (Base/Bonus/Var Mix) | `258` | `248` | `592` | `350` |
| **Row 2 Middle** | Azure / Bubble Map (City Avg LPA) | `898` | `248` | `502` | `350` |
| **Row 2 Right** | Clustered Column Chart (Salary by Exp Band) | `1448` | `248` | `436` | `350` |
| **Row 3 Full Width** | Matrix Visual (CTC Matrix + SVG Bars) | `258` | `634` | `1626` | `344` |

### Page 4: Performance & L&D (`P4_Page4_Performance_Canvas_NoText.png`)
| Visual Slot | Visual Type | X | Y | Width | Height |
|---|---|---|---|---|---|
| **Row 2 Left** | Line & Clustered Column (Rating Bell Curve) | `258` | `248` | `552` | `350` |
| **Row 2 Middle** | Line & Clustered Column (Promotions Combo) | `858` | `248` | `542` | `350` |
| **Row 2 Right** | Clustered Bar Chart (7 Training Tracks %) | `1448` | `248` | `436` | `350` |
| **Row 3 Full Width** | Matrix Visual (Talent + Star Rating SVGs) | `258` | `634` | `1626` | `344` |

### Page 5: Executive War Room (`P4_Page5_Executive_Canvas_NoText.png`)
| Visual Slot | Visual Type | X | Y | Width | Height |
|---|---|---|---|---|---|
| **Row 2 Left** | Funnel Chart (500K Recruitment Pipeline) | `258` | `248` | `492` | `350` |
| **Row 2 Middle** | Treemap (Department CTC Cost Cr) | `798` | `248` | `492` | `350` |
| **Row 2 Right** | Scatter Chart (Attrition % vs Avg Salary) | `1338` | `248` | `546` | `350` |
| **Row 3 Left** | Clustered Bar Chart (Sourcing Channels) | `258` | `634` | `452` | `344` |
| **Row 3 Right** | Matrix Visual (Health Scorecard + SVG Bar) | `758` | `634` | `1126` | `344` |

---

## 3. Slide-Out Slicer Panel 2.0 Drawer (`P4_LightPro_SlicerDrawer_NoText.png`)

| Element | Object Type | X | Y | Width | Height |
|---|---|---|---|---|---|
| **Drawer Background PNG** | Image | `1516` | `92` | `390` | `960` |
| **Drawer Header Text** | Text Box | `1544` | `108` | `280` | `48` |
| **Close (`X`) Button** | Blank Button | `1848` | `116` | `34` | `34` |
| **Slicer 1 (Department)** | Slicer (Dropdown) | `1554` | `204` | `320` | `98` |
| **Slicer 2 (City / Location)** | Slicer (Dropdown) | `1554` | `350` | `320` | `98` |
| **Slicer 3 (Job Level)** | Slicer (Dropdown) | `1554` | `496` | `320` | `98` |
| **Slicer 4 (Gender)** | Slicer (Dropdown) | `1554` | `642` | `320` | `98` |
| **Slicer 5 (Year)** | Slicer (Dropdown) | `1554` | `788` | `320` | `98` |
| **Apply & Close CTA** | Blank Button | `1546` | `974` | `336` | `50` |
