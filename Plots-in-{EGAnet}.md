Plotting in {EGAnet} has become much more flexible by passing on _most_ arguments to {GGally}'s `ggnet2` (some arguments might not change to keep a consistent {EGAnet} style to the plots). This Wiki walks through some of the flexibility available in the new {EGAnet} plots. This demonstration is only the start &ndash; you can use these plots as the foundation for your own creations. These examples will focus solely on `EGA` plotting but apply broadly to `*EGA` functions. 

<p align="center">
<b>Quick Links</b>
</p>

<p align="center">
<a href="https://github.com/hfgolino/EGAnet/wiki/Plots-in-%7BEGAnet%7D#change-legend">Legend</a>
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
