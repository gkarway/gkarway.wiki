# Cleaning Dataset
```
cat("Cleaning the programig enviornment\n")
rm(list=ls(all=TRUE))
```
```
cat("Loading Packages\n")
library(haven)
library(tidyverse)
library(caret)
library(formattable)
```
```
cat("Loading stata dataset...\n")
train_data <- read_dta("file_path") %>%
  haven::as_factor(only_labelled=TRUE)
```
```
cat("Examining missing values in the data\n")
cat("Count of total missing value in the entire data:\n")
sum(is.na(train_data))
```
```
cat("Count of total missing value in each field:\n")
sapply(train_data, function(x) sum(is.na(x)))
```
```
cat("Obtain names of fields and rows with missing values:\n")
col_with_missing_value <- names(which(colSums(is.na(train_data)) > 0)) # no missing value by field
row_with_missing_value <- names(which(rowSums(is.na(train_data)) > 0)) # no missing value by rows
```
```
cat("Creating histograms of missing values by fields and rows")
row_with_missing <- rowSums(is.na(train_data))/ dim(train_data)[2]
col_with_missing <- colSums(is.na(train_data))/ dim(train_data)[2]
hist(row_with_missing) 
hist(col_with_missing)
```
```
cat("Creating new dataframe containing no missing values\n")
# Commented the following because no missing values exists in our dataset.
#row_with_missing_value <- loyola_aki_op_d  %>%
# na.omit()
```
```
cat("Creating histograms for each fields\n")
# Step 1: identify non_numeric or binary variables 
binary_var_list <- apply(train_data,2, function(x){ all(x %in% 0:1)}) 
factor_vars_in_data_list <- train_data[, binary_var_list] 
factor_vars_list <- names(factor_vars_in_data_list)  
```
# Step 2: create a histogram for each field in the dataset
```
image_separator <- par(mfrow = c(1,1))
invisible(lapply(names(train_data)[-1], function(col_name)
{
  hist(train_data[,col_name], main = col_name, xlab = col_name, breaks = 10) 
  dev.copy(png, filename=paste0("histogram", col_name, ".png"))
  dev.off()
}))
par(image_separator)
```

```
cat("Creating summary statistics for binary fields\n")
binary_var_in_dataset <- train_data %>%
  select(all_of(factor_vars_list))
 ```
```
  train_binary_col_summary <- sapply(binary_var_in_dataset, table)
  train_binary_col_summary <- cbind(variable = row.names(train_binary_col_summary), train_binary_col_summary)
```
```
  cat("Creating summary statistics for numeric fields\n")
numeric_var_in_dataset <- train_data %>%
  select(-factor_vars_list)
numeric_var_in_dataset <- numeric_var_in_dataset %>%
  select(-encounter_id)
```

```
train_numeric_col_summary <- sapply(numeric_var_in_dataset, summary, digits=2)
train_numeric_col_summary <- cbind(variable = row.names(train_numeric_col_summary), train_numeric_col_summary)
```
# Splitting Dataset into Train and Test
```
cat("Converting outcome variable from 1 and 0 to yes and no...\n")
set.seed(1300)
d.selected_predictors$outcome01[d.selected_predictors$outcome01 == 1] <- "Yes"
d.selected_predictors$outcome01[d.selected_predictors$outcome01 == 0] <- "No"
d.selected_predictors$outcome01 <- as.factor(d.selected_predictors$outcome01)
```

```
cat("Splitting dataset into Train and Test set...\n")
set.seed(1300)
split_sample <- createDataPartition(d.selected_predictors$outcome01, p = 0.6, list = FALSE)
#define training and testing dataset  
aki_train_set <- d.selected_predictors[split_sample, ]
aki_test_set <- d.selected_predictors[-split_sample, ]
```

```
cat("Creating table of Yes and No outcome...\n")
set.seed(1300)
data.frame(table(d.selected_predictors $outcome01)) 
data.frame(table(d.train$outcome01)) 
data.frame(table(d.test$outcome01)) 
```