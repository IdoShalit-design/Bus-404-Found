# Contract: Subway board layout (128×32 HUB75)

Applies when the renderer's `BoardLayout` is `Subway`. The bus layout is unchanged.

```text
x:  0         14  18   26                    90            127
   ┌──────────────────────────────────────────────────────────┐
y0 │ (N)   ▲                                   12'           │  row 0: y 0–15
   │                                                          │
y16│ (6)   ▼                                    3'           │  row 1: y 16–31
   └──────────────────────────────────────────────────────────┘
```

| Element | Position (per row, `y0 = row*16`) | Color |
|---|---|---|
| Bullet | filled circle, center (7, y0+7), r = 7 | MTA line color (research R8) |
| Route text | centered in the bullet, size 1 (6×8); 2-char routes (`6X`, `GS`) are drawn with the `X`/`S` dropped (`6`, `S`) | black for N/Q/R/W, otherwise white |
| Direction arrow | 8×8 icon at (18, y0+4), ▲ = `N`, ▼ = `S` | line color |
| Minutes | text size 2 (12×16), right-aligned to x=127; a `'` minute tick when < 10 (as on the bus board); `ARRIVING_ICON` when 0 | green `COLOR_REALTIME` (live) |
| No data | red `-` at the minutes position, size 2; bullet and arrow omitted | `COLOR_NO_DATA` |

Rules:

- Exactly 2 rows. `render()` draws `min(count, 2)` targets in subway layout.
- A row whose target has `no_data` shows only the red `-` (FR-006, FR-007).
- The serial log line per row: `[HUB75Display]   row 0: N ▲ 12 min live` / `row 1: no data`.
- `SerialRenderer` prints the same fields: `line`, `direction`, minutes, status.
