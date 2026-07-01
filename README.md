# Point Extractor

PySide6 application to extract coordinates from plot images, similar to WebPlotDigitizer (automeris.io).

## Install

```bash
pip install -r requirements.txt
```

## Run

```bash
python src/main.py
```

## Features

- **Calibration**: Set X/Y axis reference points and values to map pixels to data coordinates
- **Point extraction**: Click on data points to get their coordinates
- **Crosshair**: Real-time coordinate display following the mouse
- **Zoom/Pan**: Mouse wheel to zoom, Ctrl+Click+Drag to pan, middle mouse to fit
- **Export**: Save extracted points to CSV or JSON
- **Undo**: Remove last point or delete selected points
- **Dark theme**: Easy on the eyes

## How to use

1. Open an image (`Ctrl+O`)
2. Calibrate axes:
   - Click X1/X2/Y1/Y2 buttons in the right panel or toolbar
   - Click on the corresponding reference points on the image
   - Enter the axis values in the spinboxes
   - Click "Apply Calibration"
3. Switch to Point Mode and click on data points to extract coordinates
4. Export results via `File > Export CSV/JSON`

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open image |
| `Ctrl+S` | Export CSV |
| `Ctrl+Z` | Undo last point |
| `Ctrl+Click+Drag` | Pan image |
| Mouse wheel | Zoom in/out |
| Middle mouse | Fit to window |
