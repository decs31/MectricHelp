---
title: "Plots"
weight: 6
params:
    menuPre: '<i class="fa-solid fa-chart-line"></i> '
---

The Plots view plots signals live or from an opened trace. The Signal List lists every message's signals in the open DBCs, and each byte of an ID no DBC has (`0x123 Byte0`). Drag a signal onto a plot, or onto Plot in a New Row. Signals can also be dragged from the Bus view's Signals panel and the Database view's tree: held over the Plots tab, a drag switches to it.

Plots work as TMtune's log plots do: rows and tabs of plots, a navigator over the whole trace, zoom and pan, and the trace's markers.

## Live
While a channel is connected, the plots follow the newest frames, the last 30 seconds by default. The Signal List sets how much they show. Pan or zoom away from the end to look back; Follow, or moving back to the end, follows again.

A signal is decoded from the whole trace the first time it's plotted, which for a long trace takes a moment, then from each frame as it arrives. A value is held until the next frame that carries it.

## Layouts
The plots, their signals and colours are a plot layout (`.csl`), saved and opened from Layout > Plots. The project keeps the layout it was saved with, and a new project starts with the layout last used.
