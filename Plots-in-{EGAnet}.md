Plotting in {EGAnet} has become much more flexible by passing on _most_ arguments to {GGally}'s `ggnet2` (some arguments might not change to keep a consistent {EGAnet} style to the plots). This Wiki walks through some of the flexibility available in the new {EGAnet} plots. This demonstration is only the start &ndash; you can use these plots as the foundation for your own creations. These examples will focus solely on `EGA` plotting but apply broadly to all `*EGA` functions and plots. 

<p align="center">
<b>Quick Links</b>: <a href="https://github.com/hfgolino/EGAnet/wiki/Plots-in-%7BEGAnet%7D#change-legend">Legend</a> | <a href="https://github.com/hfgolino/EGAnet/wiki/Plots-in-%7BEGAnet%7D#add-title">Title</a> | <a href="https://github.com/hfgolino/EGAnet/wiki/Plots-in-%7BEGAnet%7D#change-layout">Layout</a> | <a href="https://github.com/hfgolino/EGAnet/wiki/Plots-in-%7BEGAnet%7D#nodes">Nodes</a> | <a href="https://github.com/hfgolino/EGAnet/wiki/Plots-in-%7BEGAnet%7D#edges">Edges</a>
</p>

### Basic Plot

#### Make sure to load {GGally} and {ggplot2}

```
library(EGAnet); library(GGally); library(ggplot2)

plot(ega.wmt)
```
<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/b1676160-73c2-4d16-b1da-17a449e1b3bd">
</p>

### Change Legend

#### Change Legend Names

```
plot(ega.wmt, legend.names = c("Dimension 1", "Dimension 2"))
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/2a9c62a4-85c9-41a2-8d17-aa41c7c0f895">
</p>

#### Remove legend

```
plot(ega.wmt) + theme(legend.position = "none")
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/330236dc-b3f8-4d21-879f-dd7a22d52fe6">
</p>

Handling legend title and text can be done using the standard {ggplot2} `theme` arguments

### Add Title

#### Basic Title

```
plot(ega.wmt) + ggtitle("EGA Title")
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/8800b9f5-163e-4139-8f12-b153eb3d9677">
</p>

#### Adjusted Title (centered, larger size, bold)

```
plot(ega.wmt) + 
  ggtitle("Better EGA Title") +
  theme(plot.title = element_text(size = 14, face = "bold", hjust = 0.5))
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/f650ad0a-0a41-431c-9e06-a87e4691e996">
</p>

### Change Layout

For all available layout options, see documentation for {sna}'s `gplot.layout`.

#### Circle

```
plot(ega.wmt, layout = "circle")
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/d33a6714-f813-4f77-b85e-b5aadb0db3b2">
</p>

#### Eigen

```
plot(ega.wmt, layout = "eigen")
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/0fdb743d-2f9c-43c8-8edc-36ca2da1b1b8">
</p>

### Nodes

#### Change Colors Using Color Palette

```
plot(ega.wmt, color.palette = "blue.ridge2")
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/12c81f3d-2ee2-4a82-8fbd-16b971ebad17">
</p>

#### Change Colors Using HEX Codes

An awesome resource for generating color palettes: [https://coolors.co/](https://coolors.co/)

```
plot(ega.wmt, node.color = c("#F5815A", "#47BCC9"))
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/6c0c8db3-2cbe-476e-b80d-1b03de86e471">
</p>

#### Change Size

```
plot(ega.wmt, node.size = 12)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/511ec43e-f616-462b-8347-e9382228a1f1">
</p>

#### Change Size based on Node Strength

```
plot(ega.wmt, node.size = colSums(ega.wmt$network)^2 * 16)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/df0ebcc2-2d69-401c-a6ce-c004836382b8">
</p>

### Edges

#### Change Edge Size

```
plot(ega.wmt, edge.size = 12)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/b161ad07-abbd-4766-b010-7d6199554fe5">
</p>

#### Change Edge Transparency

```
plot(ega.wmt, edge.alpha = 0.1)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/c064b8c2-f08a-4e4b-8544-308d220117ea">
</p>

#### Change Edge Colors and Line Type

```
plot(
  ega.wmt, edge.alpha = 1,
  edge.lty = c( # line type
    "dashed", # positive edge first
    "solid" # negative edge second
  ),
  edge.color = c( # color
    "pink", # positive edges first
    "black" # negative edges second
  )
)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/f070efb4-e160-429b-aa23-a78a5346d4bb">
</p>

#### Positive Edges Only

```
plot(
  ega.wmt,
  edge.color = c(
    "darkgreen", # positive edges (default color)
    "white" # negative edges second
  )
)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/4555d1b0-1e46-4acd-b19c-4e071806006a">
</p>

#### Negative Edges Only

```
plot(
  ega.wmt, edge.alpha = 1, # used to increase visibility 
  edge.color = c(
    "white", # positive edges first
    "red" # negative edges (default color)
  )
)
```

<p align="center">
<img width="500px" height="400px" src="https://github.com/hfgolino/EGAnet/assets/32655669/db99110d-c4a1-4ee9-89f4-e1bd8f51c809">
</p>