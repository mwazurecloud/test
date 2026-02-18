# WRBS Event Training Scheduler — Data Update Guide

The dashboard pulls live data from two CSV files in this repo.  
No coding required. Anyone with GitHub access can update the data.

---

## ✏️ How to Update Events

1. Click on **`events.csv`** in the file list above
2. Click the **pencil icon** (✏️) in the top right of the file view
3. Edit the rows — one event per line, following this format:

```
Date,Time,Event Name,Location
Feb 24,0800-1200,Advanced Trauma Sim,Sim Main
Mar 03,0900-1200,Pediatric Sim Lab,Sim Arrowhead
```

4. Scroll down, click **"Commit changes"** → **"Commit directly to main"** → **Commit**
5. The website updates within **~60 seconds** ✅

---

## 📊 How to Update Training Metrics

1. Click on **`metrics.csv`** in the file list above
2. Click the **pencil icon** (✏️)
3. Update the numbers — one service branch per line:

```
Service,Personnel,Hours
Army,1245,4980
Navy,982,3928
Air Force,456,1824
Civ/Other,120,480
```

4. Click **"Commit changes"** → **Commit**
5. Totals calculate automatically on the dashboard ✅

---

## ⚠️ Important Rules

- **Do not change the header row** (the first line with column names)
- **Do not add extra spaces** around commas
- If an event has no time, leave it blank: `Mar 10,,All-Day Training,Sim Main`
- Date format is flexible — use whatever your team uses (Mar 10, 10 Mar, 03/10, etc.)

---

## 🔗 Quick Links

- [Edit events.csv](../../edit/main/events.csv)
- [Edit metrics.csv](../../edit/main/metrics.csv)
- [View live site](https://mwazurecloud.github.io/WRBS-Event-Training-Scheduler/)
