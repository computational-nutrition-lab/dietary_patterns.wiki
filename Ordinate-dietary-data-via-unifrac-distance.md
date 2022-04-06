# Create a food tree using your dietary data 

# This operation uses the [phyloseq](http://joey711.github.io/phyloseq/) and [ggplot2](https://ggplot2.tidyverse.org) packages.

Load data
```
# Load data
read.table

# Create a phyloseq object
phyfoods <- phyloseq(TAX, OTU, TREE, META)
```

Visualize tree

Unifrac distance
   