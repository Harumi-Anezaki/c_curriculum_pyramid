[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

# UnitLink

A standalone single-file web application for visualizing, editing, printing (A4 landscape), and exporting curriculum unit lineages (prerequisite and advanced connections) across elementary, junior high, and high school in a pyramid hierarchy.

## Features

- **12-Grade Pyramid Auto-Layout**: Automatically arranges unit cards from Grade 1 (bottom) to Grade 12 (top) across school-stage zones (Elementary, Junior High, High School) and color-coded curriculum domains.
- **Recursive Prerequisite & Advanced Lineage Tracing**: Clicking any unit highlights all prerequisite ancestor units and edges in blue, and all advanced descendant units and edges in orange.
- **Real-Time Search & Domain Filtering**: Supports instant case-insensitive keyword search across unit titles, grades, summaries, and keywords, along with domain-specific filtering.
- **Intuitive Unit & Edge Editing**: Add, edit, and delete units directly in the UI, or use Arrow Connect Mode to link units with prerequisite (solid) or related (dashed) edges and optional notes.
- **Multi-Subject JSON Management & Import/Export**: Import multiple subject JSON files via drag-and-drop, file picker, or direct JSON paste in the left sidebar, and switch, rename, or export each subject individually.
- **A4 Landscape 1-Page Optimized Printing**: Generates a dedicated vector SVG fitted cleanly onto a single A4 landscape sheet—printing either the selected unit's lineage or the entire active subject map when no unit is selected.
- **Self HTML Clone (Single-File Save)**: Exports a self-contained `.html` file embedding all edited subject data in one click for offline archiving and sharing.

## Requirements

- Any modern web browser (latest Google Chrome, Microsoft Edge, Safari, or Firefox)
- Zero server, build tools, or external packages required (works completely offline)
- For printing, A4 Landscape page setup in the browser print dialog is recommended

## Installation & Usage

1. Open `index.html` directly in your web browser (loads an embedded "Arithmetic & Mathematics" sample dataset with 31 units and 37 edges by default).
2. Drag the canvas to pan, scroll the mouse wheel or use the bottom-left buttons to zoom, and click "Fit View" (`全体表示`) to frame the entire map.
3. Click any unit card to highlight its prerequisites (blue) and advanced units (orange), edit its fields in the right side panel, or jump smoothly to connected units.
4. Use "+ Add Unit" (`＋ 単元を追加`) and "Arrow Connect Mode" (`矢印接続モード`) at the top-left of the canvas to edit the map, or use "+ Import JSON" (`＋ JSONを取り込む`) in the left sidebar to add and switch subjects.
5. To save your work, click "Save JSON" (`JSON保存`) on a subject card in the left sidebar to download a `.json` file, or click "Self HTML Clone" (`自己HTML複製`) in the top-right header to download an updated standalone `.html` file.

## Configuration & JSON Data Format

- No environment variables or API keys are required (the application makes zero external network requests).
- Imported and exported subject JSON files follow this schema:

```json
{
  "subject": "算数・数学",
  "curriculumVersion": "平成29・30年告示 学習指導要領",
  "domains": [
    { "id": "num", "name": "数と計算 / 数と式", "color": "#2563eb" }
  ],
  "nodes": [
    {
      "id": "j2_03",
      "title": "一次関数",
      "stage": "junior_high",
      "grade": "中2",
      "gradeOrder": 8,
      "domainId": "num",
      "summary": "y=ax+bの変化の割合・傾き・切片を理解する。",
      "keywords": ["一次関数", "傾き", "切片"]
    }
  ],
  "edges": [
    {
      "id": "edge_12",
      "source": "e6_02",
      "target": "j2_03",
      "type": "prerequisite",
      "label": "比例から切片のある一次関数へ"
    }
  ]
}
```

- `stage` accepts `"elementary"` (`gradeOrder` 1–6), `"junior_high"` (7–9), or `"high_school"` (10–12).
- `edges[].type` accepts `"prerequisite"` (solid arrow) or `"related"` (dashed arrow).
- Importing a single unit node object (a JSON object containing `id` and `title`) directly is also supported.

## Notes & Limitations

- Edits are held in memory without `localStorage` auto-save; always export via "Save JSON" (`JSON保存`) or "Self HTML Clone" (`自己HTML複製`) before closing or reloading the browser tab.
- Unit card positions are automatically computed by grade order (`gradeOrder`) and domain order to preserve the pyramid hierarchy; manual free-drag positioning of individual nodes is not used.
- Because "Self HTML Clone" relies on the single-file HTML structure, do not remove or alter the `#embedded-data` script element inside `index.html`.
