**Day 15 What should the model predict?**
## Based on the input text or chat model should categorize which bucket the text falls into.
## Build Supervised learning model based on input(X or text) predicts one of 77 outputs(Y or Category)

## Classification Problem
Based on input query of a customer map it to one of 77 categories.

## Source
https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets

## License
Creative Commons Attribution 4.0 International

# Number of labels in train data
77 based on unique values

## Train and test sizes
training rows:  10003
testing rows:  3080

## Number of examples:
13083

**Day 16 Inspect the dataset and understand its labels**
# highest => card_payment_fee_charged-187
# lowest => contactless_not_working-35
test split has distribution similar to training split.
Training data has high distribution with lowest category being 35 highest being 187
Model might be attuned to spot higher category count query over lowest ones
Test has similar propotion of intents as that of training split but it might not help the model in its precision TP / TP + FP 

**Day17 Validate text and label integrity**

- Whitespaces:0
- empty text:0
- Two column names are not mixed up
- Cleaning not required as longest (79 words) and shortest text are meaningful 

**Day18 Create a training/validation split**
# stratification tries to maintain similar proportion of target in the validation split in relative to training split.

 - Seed 42
 - Patition size train/validation :: 8002/2001
 - No overlaps found between validation and train sets
 - Category proportions are nearly indentical which alludes to effective startification
 - Asserting the test_data set with original banking test data confirms there is no modification which implies test_data from banking77 is not tampered with.


 **Day 19 Establish a majority-class baseline**
 
 - Model has been configured to recoginze majority to establish
 baseline performance
 - recall 1.0; precision 0.02;  accuracy 0.02    for card_payment_fee_charged intent only
 - Based on Model orientation and prediction accuracy is reasonable as model predicts majority category 38 samples correctly out of 2001.   
 
