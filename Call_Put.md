Call
	Buy Contract 	[Pay Premium]
		Loss-> Premium -> Profit -> unlimited-premium direction ------> Grow
	Sell Contract	[Get Premium]
		Loss -> unlimited -> Profit -> Premium  direction <---------- Loss
Put

	Buy Contract	[Pay Premium]
		Loss-> Premium -> Profit -> unlimited - premium direction <------------ Loss
	Sell Contract	[Get Premium]
		Loss -> Unlimited -> profit -> premium  direction ---------------> Grow
**CALL Graph**
  * Buy Contract [Cost 25000, Premium 100]
```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: '#000000'
      showDataLabel: true
---
xychart
    title "Buy Contract"
    x-axis "Expiry Price" [24700,24800,24900,25000,25100,25200,25300,25400,25500,25600,25700,25800] 
    y-axis "Profit Loss" -100 --> 900
    line [-100, -100, -100, -100, 0, 100, 200, 300, 400, 500, 600, 700]
```
* Sell Contract [cost 25000, Premium 100]

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: '#000000'
      showDataLabel: true
---
xychart
    title "Buy Contract"
    x-axis "Expiry Price" [24700,24800,24900,25000,25100,25200,25300,25400,25500,25600,25700,25800]
    y-axis "Profit Loss" -900 --> 300
    line [100, 100, 100, 100, 0, -100, -200, -300, -400, -500, -600, -700]
```

**PUT Graph**
  * Buy Contract [Cost 25000, Premium 100]
```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: '#000000'
      showDataLabel: true
---
xychart
    title "Buy Contract"
    x-axis "Expiry Price" [24700,24800,24900,25000,25100,25200,25300,25400,25500] 
    y-axis "Profit Loss" -100 --> 900
    line [200, 100, 0, -100, -100, -100, -100, -100, -100]
```
* Sell Contract [cost 25000, Premium 1000]

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: '#000000'
      showDataLabel: true
---
xychart
    title "Buy Contract"
    x-axis "Expiry Price" [24700,24800,24900,25000,25100,25200,25300,25400,25500] 
    y-axis "Profit Loss" -900 --> 300
    line [-200, -100, 0, 100, 100, 100, 100, 100, 100]
```
