## Objective

**The objective of today's challenge is to investigate and identify the
anamolous temperature event in Antarctica last month.**

You must satisfy as many of the following _stages_ of this exploratory data
science project as you can to the best of your abilities. More specific elements
to be satistfied are detailed in the final _stage_ but the previous stages will
be satisfied along the way.

<br>

### Stage 1: Data Extraction

All too often it is necessary to wrangle some large dump of data in a
problematic format before real analysis can even begin. Even with the impressive
computational power afforded by a dedicated compute node, dealing with the
initial format of the data will be a challenge unto itself. It is in fact
possible to wrangle the content of this data on modest hardware with proper care
and attention paid to efficient methods and custom code. Luckily we have
powerful machines and fast connected storage.

In this stage of the competition, participants are expected to deal with these
data; transforming, filtering, and extracting relevant portions of the dataset
into smaller, logically composed subsets (e.g., by region, by variable, or by
time). This stage is likely going to be revisited throughout the competition as
you explore new avenues of inquiry.

It isn't necessarily required to merge and transform the _full_ dataset;
however, doing so might allow you to explore other features within the data
beyond the bare minimum of the insights you must provide.

Given the limited time available, points will be awarded for practicality
and creativity. Sequences of command-line tools used or custom code developed
for these purposes should be documented appropriately.

**Note: Participants have the option to neglect this stage and jump ahead. Doing
so is at the loss of two points. An already preprocessed, more memory
efficient copy of the data can be provided upon request.**

<br>

### Stage 2: Data Validation

One of the difficult aspects of data science is in assessing the quality of data
available for a given purpose. The expectation is that participants will investigate the
quality of the data present, either in full or in part.

Any specific line of inquiry (in visualization or in pursuing particular insights) is
expected to have been assessed for missing or bad data. Specifically, the degree to which
missing/bad data is imputed or dealt with, points will be awarded for reasoning about why
it is or isn't appropriate to use a particular method or make a specific assumption.

<br>

### Stage 3: Descriptive Analysis

Explore the boundaries of the data available.

This should includes informative summary statistics relevant to the portion of
the dataset in question. Given that the dataset itself are summary statistics,
these could be higher level aggregations, e.g., by station/region and over time.

This stage is a catch all for any number of insights you might pursue within the
data.

<br>

### Stage 4: Informative Visualizations

Out of the _billions_ of observations that comprise the raw data, charts and
visualizations; both classic and exotic, can be the most compelling output of a
data science project. Especially to the degree that it allows one to convey a
story to an audience that would otherwise be inaccessible.

This dataset provides multiple dimensions across both space and time. Points
will be awarded for the density of information carried by a visualization and in
particular its quality and elegance.

**Better graphics capture the attention of more people.**

<br>

### Stage 5: Insights

**Main Challenge**

- How many stations are/were in Antarctica? (ever)
- How many stations are active today?
- Show the geographic distribution of stations on a map/chart.
- What is the earliest station?
- What is the newest station?
- Identify the station with the most significant temperature anomaly.
- For that station, visualize historical trends in comparison to the 2022 values.
- Measure the deviation from the mean. How do you define the expected value?

**Bonus (2 points)**

- Produce a heat map over Antarctica showing the geographic distribution of deviations from the norm during the peak of the event.

<br>

---

Previous: **[Dataset](Dataset)** &nbsp; | &nbsp;
Next: **[Submission](Submission)**
