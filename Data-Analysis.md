# Data Analysis

### Statistical Software
* [R](https://www.r-project.org/)
* [RStudio](https://www.rstudio.com/) 
* [BradleyTerry2 Github Repository](https://github.com/hturner/BradleyTerry2)

### Bradley-Terry Model
Excel was used to aggregate our participant data, perform the necessary transformations and counts, and generate the tables needed for the BT Model. These tables were saved as individual excel files (drugData.xlsx and categoryData.xlsx) and imported into RStudio.

Apply equal levels to the drug columns (to avoid receiving an error from the BradleyTerry package):
```
> levels(drugData.xlsx$drug1) <- c("Alprazolam", "Amitriptyline", "Amlodipine", "Amoxicillin", "Apixaban", "Aspirin", "Azithromycin", "Ciprofloxacin", "Citalopram", "Clonazepam", "Glyburide", "Ibuprofen", "Liraglutide", "Lisinopril", "Lorazepam", "Losartan", "Metformin", "Naproxen", "Rivaroxaban", "Sertraline", "Warfarin") 
```
```
> levels(drugData.xlsx$drug2) <- c("Alprazolam", "Amitriptyline", "Amlodipine", "Amoxicillin", "Apixaban", "Aspirin", "Azithromycin", "Ciprofloxacin", "Citalopram", "Clonazepam", "Glyburide", "Ibuprofen", "Liraglutide", "Lisinopril", "Lorazepam", "Losartan", "Metformin", "Naproxen", "Rivaroxaban", "Sertraline", "Warfarin") 
```

Run the model package and generate coefficients:
```
> drugModel <- BTm(cbind(win1, win2), drug1, drug2, ~ drug, id = "drug", data = <file_name>)
```

View the results:

```
> drugModel
``` 

Plot the results:
```
> BTabilities(drugModel)
> library("qvcalc")
> drugs.qv <- qvcalc(BTabilities(drugModel))
```
```
> plot(drugs.qv, levelNames = c("Alprazolam", "Amitriptyline", "Amlodipine", "Amoxicillin", "Apixaban", "Aspirin", "Azithromycin", "Ciprofloxacin", "Citalopram", "Clonazepam", "Glyburide", "Ibuprofen", "Liraglutide", "Lisinopril", "Lorazepam", "Losartan","Metformin", "Naproxen", "Rivaroxaban", "Sertraline", "Warfarin"))
```

Customizing the R-generated Plot:
Create a list of all 21 drug options:
```
> list <- c("Alprazolam", "Amitriptyline", "Amlodipine", "Amoxicillin", "Apixaban", "Aspirin", "Azithromycin", "Ciprofloxacin", "Citalopram", "Clonazepam", "Glyburide", "Ibuprofen", "Liraglutide", "Lisinopril", "Lorazepam", "Losartan","Metformin", "Naproxen", "Rivaroxaban", "Sertraline", "Warfarin")
```
Set this list as the x-axis labels
```

```

* * *

For comparison by drug class:
```
> levels(categoryData.xlsx$category1) <- c("Anticoagulant", "Antidepressant", "Benzodiazepine", "Antibiotic", "Antidiabetic", "Antihypertensive", "NSAID") 
```
```
> levels(categoryData.xlsx$category2) <- c("Anticoagulant", "Antidepressant", "Benzodiazepine", "Antibiotic", "Antidiabetic", "Antihypertensive", "NSAID") 
```


### Time Analysis
* Total Duration
* Average Time between each Choice
* For each individual, list pair(s) in which time elapsed between choices were over 3x-5x the standard deviation 

### Goodness of Fit
