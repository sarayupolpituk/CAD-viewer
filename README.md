# 🗂️ CAD Viewer — DWG · DXF · STL · PDF

A free, browser-based CAD file viewer. No installation required. Works on any device with a browser.

## ✅ Supported Formats

| Format | Support | Notes |
|--------|---------|-------|
| **DXF** | ✅ Full | Lines, circles, arcs, polylines, text |
| **STL** | ✅ Full | Binary & ASCII, 3D interactive viewer |
| **PDF** | ✅ Full | All pages rendered, zoomable |
| **DWG** | ⚠️ Notice | Redirects to free online viewers (proprietary format) |

## 🚀 Deploy to GitHub Pages (5 minutes)

### Step 1 — Create a new repository
1. Go to [github.com/new](https://github.com/new)
2. Name it `cad-viewer` (or anything you like)
3. Set to **Public**
4. Click **Create repository**

### Step 2 — Upload the file
1. Click **Add file → Upload files**
2. Upload `index.html`
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages
1. Go to **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / `(root)`
4. Click **Save**

### Step 4 — Share with your team!
Your viewer will be live at:
```
https://YOUR-USERNAME.github.io/cad-viewer/
```

Share this link — your team can open any DXF, STL, or PDF directly in the browser. **No login, no install needed.**

---

## 🎮 How to Use

| Action | How |
|--------|-----|
| Open file | Click **+ OPEN FILE** or drag & drop |
| Multiple files | Load multiple files, click to switch |
| Pan (DXF) | Scroll the drawing area |
| Zoom | 🔍/🔎 buttons or scroll wheel |
| Fit to view | Double-click canvas or **FIT** button |
| 3D rotate (STL) | Click & drag |
| 3D zoom (STL) | Scroll wheel |
| Toggle wireframe | ⬡ button (STL only) |
| PDF pages | ◀ ▶ navigation buttons |

---

## 📝 DWG Note

DWG is a **proprietary binary format** owned by Autodesk. Parsing it in the browser requires a paid Autodesk library. For DWG files, the viewer directs users to:
- [Autodesk Viewer](https://viewer.autodesk.com) (free, upload & share)
- [ShareCAD](https://sharecad.org) (free, no login)

**Tip:** In AutoCAD, save/export as **DXF** to view here directly.

---

## 🛠️ Technical Stack

- Pure HTML + JavaScript (single file, no framework)
- [Three.js r128](https://threejs.org/) — STL 3D rendering
- [PDF.js 3.11](https://mozilla.github.io/pdf.js/) — PDF rendering
- Custom DXF parser (LINE, CIRCLE, ARC, LWPOLYLINE, TEXT)
- Zero dependencies to install, no build step

---

## 📁 Repository Structure

```
cad-viewer/
└── index.html    ← Everything in one file
└── README.md     ← This file
```

---

*Built for team CAD file review. Free forever.*
