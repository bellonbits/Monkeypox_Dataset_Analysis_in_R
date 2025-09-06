# Monkeypox Dataset Analysis in R - Complete Guide

## 1. Introduction

This guide will help you analyze Monkeypox (MPX) case data using R. The dataset includes important information about each case such as:

- Case ID and date of symptom onset
- Geographic location (county)
- Patient demographics (sex, age, occupation)
- Medical information (case status, clinical presentation, lab diagnosis)
- Travel history and destinations

We will learn how to:
- Import and clean the data
- Explore the data with summary statistics
- Create meaningful visualizations
- Perform statistical tests to find patterns

## 2. Setting Up R and Loading Data

First, we need to install and load the required packages, then import our dataset.

```r
# Install the tidyverse package if you don't have it
install.packages("tidyverse")

# Load the tidyverse package for data manipulation and visualization
library(tidyverse)

# Import the dataset
cases <- read.csv("cases.csv")

# Convert text columns to proper data types for analysis
cases <- cases %>%
  mutate(
    Date_Onset = as.Date(Date_Onset, format="%m/%d/%Y"),
    County = as.factor(County),
    Sex = as.factor(Sex),
    Occupation = as.factor(Occupation),
    Case_Status = as.factor(Case_Status),
    Lab_Diagnosis = as.factor(Lab_Diagnosis),
    Travel_History = as.factor(Travel_History),
    Travel_Destination = as.factor(Travel_Destination)
  )
```

**What this does:** We convert date columns to proper date format and categorical variables (like county, sex) to factors so R can work with them correctly in our analysis.

## 3. Basic Data Exploration

Let's start by understanding what our data looks like.

```r
# How many total cases do we have?
nrow(cases)

# What's the age range of patients?
summary(cases$Age)

# How many cases in each county?
cases %>% count(County)

# How many male vs female cases?
cases %>% count(Sex)

# For cases with travel history, where did they travel?
cases %>% filter(Travel_History == "Yes") %>% count(Travel_Destination)
```

**What this tells us:** These commands give us basic counts and summaries to understand the size and scope of our outbreak data.

## 4. Creating Visualizations

Visual representations help us see patterns in the data more clearly.

### 4.1 Cases by Geographic Location

```r
cases %>%
  ggplot(aes(x=County, fill=Case_Status)) +
  geom_bar(position="dodge") +
  labs(title="Cases by County and Case Status", 
       x="County", 
       y="Number of Cases")
```

**What this shows:** A bar chart comparing how many suspected vs confirmed cases exist in each county.

### 4.2 Age Distribution of Cases

```r
cases %>%
  ggplot(aes(x=Age, fill=Sex)) +
  geom_histogram(bins=5, position="dodge") +
  labs(title="Age Distribution by Sex", 
       x="Age", 
       y="Number of Cases")
```

**What this shows:** A histogram showing which age groups are most affected, separated by sex.

### 4.3 Travel Destinations

```r
cases %>%
  filter(Travel_History == "Yes") %>%
  ggplot(aes(x=reorder(Travel_Destination, Travel_Destination, length))) +
  geom_bar(fill="steelblue") +
  coord_flip() +
  labs(title="Travel Destinations for Cases with Travel History", 
       x="Destination", 
       y="Number of Cases")
```

**What this shows:** Which countries or regions cases visited before becoming ill.

### 4.4 Timeline of the Outbreak

```r
cases %>%
  count(Date_Onset) %>%
  ggplot(aes(x=Date_Onset, y=n)) +
  geom_line(color="red", size=1.2) +
  geom_point(size=3) +
  labs(title="Timeline of Monkeypox Cases", 
       x="Date of Symptom Onset", 
       y="Number of Cases")
```

**What this shows:** How the outbreak developed over time (called an epidemic curve).

## 5. Statistical Testing

Now we can test specific hypotheses about our data.

### 5.1 Testing if Case Status Depends on Sex

```r
# Create a cross-tabulation table
tbl1 <- table(cases$Sex, cases$Case_Status)

# Perform chi-square test
chisq.test(tbl1)
```

**What this tests:** Whether men and women have different rates of confirmed vs suspected cases.

### 5.2 Comparing Ages Between Case Types

```r
# Compare average age between suspected and confirmed cases
t.test(Age ~ Case_Status, data=cases)
```

**What this tests:** Whether confirmed cases tend to be older or younger than suspected cases.

### 5.3 Testing Age Differences Across Counties

```r
# Analysis of variance (ANOVA) test
anova_model <- aov(Age ~ County, data=cases)
summary(anova_model)

# If significant, see which counties differ from each other
TukeyHSD(anova_model)
```

**What this tests:** Whether the average age of cases varies significantly between different counties.

### 5.4 Predicting Case Confirmation

```r
# Create a binary outcome variable (1 = confirmed, 0 = suspected)
cases <- cases %>%
  mutate(Confirmed_Binary = ifelse(Case_Status == "Confirmed", 1, 0))

# Build a logistic regression model
log_model <- glm(Confirmed_Binary ~ Age + Sex + Travel_History,
                 data=cases, family="binomial")

# View the results
summary(log_model)
```

**What this tests:** Which factors (age, sex, travel history) best predict whether a case will be confirmed through testing.

## 6. Calculating Confidence Intervals

```r
# Get 95% confidence interval for the average age
t.test(cases$Age)$conf.int
```

**What this gives us:** A range of values where we can be 95% confident the true average age falls.
- Monitor the outbreak's progress over time

This comprehensive analysis provides both descriptive insights and statistical evidence to support public health decision-making during an outbreak response.
