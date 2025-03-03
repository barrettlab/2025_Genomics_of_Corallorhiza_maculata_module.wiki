Welcome to the 2025_Genomics_of_Corallorhiza_maculata_module wiki!

# **STEM Educational Module: Mycoheterotrophic Orchids & Genomics**

## **Introduction**
Welcome to this STEM module designed for tenth-grade biology students and teachers in rural West Virginia! This module explores how plants that don’t photosynthesize—mycoheterotrophic orchids—can help us understand genetics, evolution, and ecological interactions. By using real genomic data, students will develop research skills and explore career paths in STEM fields.

### **Module Overview**
This 3-week curriculum consists of nine lessons (~30-40 minutes each) that align with the West Virginia Department of Education (WVDE) Biology Standards:

- **Interdependent Relationships in Ecosystems (IRE)**
- **Inheritance and Variation of Traits (IVT)**
- **Natural Selection and Evolution (NSE)**

Each lesson builds on the last, guiding students from fundamental genomics concepts to hands-on data analysis in RStudio.

## **Module Theme:**
**“If plants are stuck in the ground, how do they move around?—How far do pollen and seeds of these MH orchids move, and what does it mean for their genetic diversity?”**

## **Learning Objectives:**
By the end of this module, students will be able to:
1. Explain what genomics is and why it is useful.
2. Describe how mycoheterotrophic orchids survive without photosynthesis.
3. Understand how gene flow and genetic diversity affect plant populations.
4. Learn the basics of sequencing and population genomics.
5. Use RStudio Cloud to analyze and visualize real genomic data.
6. Develop and test scientific hypotheses using population genetics tools.
7. Interpret results from genomic data and discuss their implications for conservation and evolution.

## **Lesson Structure**
Each lesson will be available as a separate page in this GitHub Wiki. At the end of each page, you’ll find a link to the next lesson.

1. **Introduction to Genomics – Why is Genomics Useful?**
2. **Introduction to Parasites, Orchid Biology, and the Spotted Coralroot**
3. **Data Analysis – How Do We Gather and Analyze Genomic Data?**
4. **Data Interpretation – Did We Support Our Hypothesis?**
5. *More lessons to come...*

## **Pre-Assessment**
Before we begin, take a short pre-assessment quiz to gauge your current understanding. [Google Forms Link]

---
➡ **Next Lesson: [Introduction to Genomics – Why is Genomics Useful?](#)**


# **Lesson 1: Introduction to Genomics – Why is Genomics Useful?**

## **Overview**
In this lesson, we will explore the field of genomics and why it is important for understanding the natural world. We will introduce key concepts such as genetic variation, population genomics, and sequencing technologies, which will help us analyze the movement and diversity of mycoheterotrophic orchids.

### **Learning Objectives**
By the end of this lesson, students will be able to:
- Define genomics and explain its importance in biology.
- Describe different sequencing methods and their applications.
- Explain how genomics helps us study genetic diversity and evolution.
- Understand why plant genomics is important for conservation and research.

## **What is Genomics?**
Genomics is the study of all the DNA in an organism, including its genes and how they function together. Unlike genetics, which focuses on individual genes, genomics examines the entire genetic blueprint of an organism.

![Genomics Overview](#) *(Placeholder for figure: Diagram of DNA -> Gene -> Genome)*

### **Why is Genomics Important?**
Genomics helps us answer questions like:
- How do species evolve and adapt to their environments?
- What genetic differences exist between populations?
- How can we use genetic information to conserve endangered species?
- How do plants interact with their environment at the genetic level?

## **Introduction to Genetic Variation**
Every organism has a unique genetic makeup. Small changes in DNA, called mutations, can accumulate over time, leading to genetic diversity within and between populations. Studying this variation allows scientists to:
- Track gene flow between populations.
- Identify adaptations to different environments.
- Understand evolutionary relationships.

![Genetic Variation](#) *(Placeholder for figure: Diagram showing mutations and genetic variation in populations)*

## **Sequencing Technologies: How Do We Study Genomes?**
Modern sequencing methods allow scientists to read DNA quickly and accurately. Some common methods include:
- **Whole Genome Sequencing (WGS)** – Reading the entire DNA sequence of an organism.
- **Transcriptomics** – Studying RNA to understand which genes are active.
- **Reduced Representation Sequencing** – Focusing on a subset of the genome to study variation efficiently.

### **ISSR-seq: A Method We Will Use**
ISSR-seq (Inter-Simple Sequence Repeat sequencing) is a reduced representation sequencing method that focuses on specific regions of the genome to analyze genetic diversity.
- This method is efficient for studying population-level differences.
- It helps us track gene flow and migration patterns in mycoheterotrophic orchids.

## **How Can Genomics Benefit the Natural World?**
Genomics is widely used in conservation, agriculture, and medicine. Some benefits include:
- Identifying populations at risk of extinction.
- Tracking invasive species and their genetic diversity.
- Improving crop breeding and disease resistance.
- Understanding ecosystem dynamics and species interactions.

## **Synthesis Question**
Think about what you’ve learned in this lesson. Answer the following question in a short response:

**Why do scientists study genetic variation in plant populations? How can this information be useful for conservation and understanding evolution?**

[Submit your answer here](#) *(Google Forms link placeholder)*

---
➡ **Next Lesson: [Introduction to Parasites, Orchid Biology, and the Spotted Coralroot](#)**

# **Lesson 2: Introduction to Parasites, Orchid Biology, and the Spotted Coralroot**

## **Overview**
In this lesson, we will explore how some plants survive without photosynthesis. We will focus on mycoheterotrophic orchids, particularly the spotted coralroot (*Corallorhiza maculata*), and discuss how they obtain nutrients, reproduce, and disperse their seeds.

### **Learning Objectives**
By the end of this lesson, students will be able to:
- Explain the basics of photosynthesis and why most plants rely on it.
- Describe different plant nutritional strategies, including parasitism and mycoheterotrophy.
- Understand how orchids reproduce and disperse their seeds.
- Recognize the importance of genetic diversity and gene flow in plant populations.

## **Why Do Most Plants Need Photosynthesis?**
Plants use sunlight to convert carbon dioxide and water into food through photosynthesis. This process provides energy and organic matter needed for growth. Most plants have leaves and roots to absorb sunlight, water, and nutrients from the soil.

However, some plants have evolved alternative survival strategies that allow them to bypass photosynthesis altogether.

## **Alternative Nutritional Strategies in Plants**
Some plants do not rely solely on photosynthesis for energy. Here are two unique strategies:

- **Carnivory** – Plants like the Venus flytrap catch and digest insects to supplement their nutrient intake.
- **Parasitism** – Some plants, like dodder, steal nutrients from other plants by attaching to their stems.

## **Mycoheterotrophy: Plants That Steal from Fungi**
Mycoheterotrophic plants are parasites of fungi. Instead of performing photosynthesis, they obtain nutrients by tapping into the underground networks of mycorrhizal fungi, which normally form beneficial relationships with trees.

### **The Spotted Coralroot: A Mycoheterotrophic Orchid**
The spotted coralroot (*Corallorhiza maculata*) is a leafless orchid that lives entirely underground for much of its life. It lacks chlorophyll and instead obtains nutrients from mycorrhizal fungi, which in turn associate with trees.

**Key features of *Corallorhiza maculata***:
- No leaves or roots in the traditional sense.
- Emerges above ground only to flower and produce seeds.
- Reproduces sexually through pollination.
- Produces tiny, dust-like seeds that lack stored nutrients.

## **The Challenge of Moving Around: Pollen and Seeds**
Since plants are stationary, they rely on external forces to spread their genetic material.
- **Pollen dispersal** – Orchids use insects, wind, or other vectors to transfer pollen from one plant to another.
- **Seed dispersal** – Orchid seeds are tiny and can be carried by the wind over long distances. However, they require a mycorrhizal fungus to germinate and grow, which limits their successful establishment.

### **Gene Flow and Why It Matters**
Gene flow is the movement of genetic material between populations. It is essential for maintaining genetic diversity, which helps populations adapt to changing environments. Scientists use genetic data to:
- Measure gene flow between plant populations.
- Determine how far pollen and seeds travel.
- Understand how isolated or connected populations are.

## **Synthesis Question**
Think about what you’ve learned in this lesson. Answer the following question in a short response:

**How does mycoheterotrophy differ from other plant nutritional strategies, and why might gene flow be especially important for mycoheterotrophic orchids?**

[Submit your answer here](#) *(Google Forms link placeholder)*

---
➡ **Next Lesson: [Data Analysis – How Do We Gather and Analyze Genomic Data?](#)**

# **Lesson 3: Data Analysis – How Do We Gather and Analyze Genomic Data?**

## **Overview**
In this lesson, we will explore how scientists gather and analyze genomic data. We will introduce a method called ISSR-seq, learn how to use RStudio Cloud for basic data analysis, and prepare to investigate genetic diversity and gene flow in *Corallorhiza maculata*.

### **Learning Objectives**
By the end of this lesson, students will be able to:
- Understand how reduced representation sequencing methods like ISSR-seq work.
- Set up an RStudio Cloud account and begin using R for genomic data analysis.
- Load and explore genomic datasets in R.
- Visualize population localities on a map using R.

## **Recap: ISSR-seq and Population Genomics**
In Lesson 1, we introduced ISSR-seq (Inter-Simple Sequence Repeat sequencing), a method that sequences specific regions of the genome to analyze genetic diversity.
- This method is useful for population-level studies.
- It helps scientists detect genetic differences and measure gene flow between populations.

## **Setting Up RStudio Cloud for Data Analysis**
We will use **RStudio Cloud**, a web-based version of RStudio, to analyze genomic data. Follow these steps to set up your account:
1. Go to [RStudio Cloud](https://posit.cloud/).
2. Sign up for a free account.
3. Create a new project.
4. Open the R console to begin working with data.

## **Loading the Data**
We will analyze genomic data from *Corallorhiza maculata*. The following files will be used:
- **Genotypic Data:** `C_maculata_SNPs.vcf` (Variant Call Format file)
- **Metadata:** `C_maculata_strata.txt` (A tab-separated file containing individual and population names)
- **Geographic Coordinates:** `gps.csv` (A CSV file with latitude and longitude of each sample)

### **Step 1: Upload the Data to RStudio Cloud**
1. Download the dataset from the provided link.
2. In RStudio Cloud, click the **Upload** button in the **Files** tab.
3. Select and upload `C_maculata_SNPs.vcf`, `C_maculata_strata.txt`, and `gps.csv`.

### **Step 2: Load the Required Packages in R**
To analyze and visualize the data, we need to install and load a few R packages:
```r
install.packages(c("tidyverse", "vcfR", "adegenet", "ggplot2", "maps"))
library(tidyverse)
library(vcfR)
library(adegenet)
library(ggplot2)
library(maps)
```

### Load data

```{r}
vcf <- read.vcfR("C_maculata_SNPs.vcf")

# Load metadata
metadata <- read.delim("C_maculata_strata.txt", header=TRUE)

# Load geographic coordinates
gps <- read.csv("gps.csv")

# Plot population localities
world <- map_data("world")

ggplot() +
  geom_polygon(data = world, aes(x = long, y = lat, group = group), fill = "lightgray", color = "black") +
  geom_point(data = gps, aes(x = Longitude, y = Latitude), color = "red", size = 3) +
  theme_minimal() +
  labs(title = "Sampling Locations of *Corallorhiza maculata* Populations",
       x = "Longitude", y = "Latitude")
```

## Developing Hypotheses

Each student group will:
 - Choose three populations from the metadata file.
 - Develop a hypothesis about how the populations will differ genetically.
 - Predict whether gene flow has occurred between them.

### Example Hypothesis:

"We predict that populations closer together geographically will have more similar genetic variation due to higher rates of gene flow."

## Synthesis Question

**Why is it important to analyze the geographic distribution of populations before studying their genetic differences? How might geography influence gene flow?**

[Submit your answer here](#) *(Google Forms link placeholder)*


# **Lesson 4: Data Interpretation – Did We Support Our Hypothesis?**

## **Overview**
In this lesson, we will analyze our genomic data to determine whether our hypotheses about gene flow and population differences in *Corallorhiza maculata* are supported. We will introduce two key population genetics tools: Principal Component Analysis (PCA) and F-statistics (Fst), and use them to interpret our results.

### **Learning Objectives**
By the end of this lesson, students will be able to:
- Perform Principal Component Analysis (PCA) to visualize genetic differences among populations.
- Calculate Fst to measure genetic differentiation.
- Interpret results to assess gene flow and population structure.

## **Recap: Genetic Data and Hypotheses**
In Lesson 3, we plotted our population locations and formed hypotheses about genetic differences and gene flow between populations. Now, we will analyze the genetic data to test these predictions.

## **Performing Principal Component Analysis (PCA)**
PCA is a method that simplifies complex genetic data and allows us to visualize population structure.

### **Step 1: Convert VCF Data to a Genind Object**
```r
# Load required libraries
library(adegenet)
library(vcfR)

# Convert VCF file to genind format
gen_data <- vcfR2genind(read.vcfR("C_maculata_SNPs.vcf"))

# Perform PCA
pca_results <- dudi.pca(tab(gen_data, NA.method="mean"), scannf=FALSE, nf=2)

# Plot PCA
scatter(pca_results, posi="bottomright", label=TRUE)
```

## Now, let's run Fst

```{r}
library(hierfstat)

# Convert genind object to hierfstat format
gen_hierfstat <- genind2hierfstat(gen_data)

# Compute pairwise Fst
fst_results <- pairwise.WCfst(gen_hierfstat)

# Display results
fst_results
```