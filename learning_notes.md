**Day 15 What should the model Predict**
## Based on the input text or chat model should categorize which bucket the text falls into.
## Build Supervised learning model based on input(X or text) predicts one of 77 outpus(Y or Category)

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

## NUmber of examples:
13083

**Day 16 Inspect the dataset and understand its labels**
# highest => card_payment_fee_charged-187
# lowest => contactless_not_working-35
test split has equal distribution over training split which has varied distribution
Training data has high distribution with lowest category being 35 highest being 187
Model migh be attuned to spot higher category count query over lowest ones
Test has equal distribution but it might not help the model in it's precision TP / TP + FP 

**Day17 Validate text and label integrity**

- Whitesapces:0
- empty text:0
- Two column names are not mixed up
- Cleaning not required as longest (79 words) and shortest text are meaningful 

**Day18 Create a training/validation split**
# stratification tries to maintain similar propotion of target in the validation split in regards to training split.

 - Seed 42
 - Patition size train/validation :: 8002/2001
 - No overlaps found in split between validation and train sets
 - Category proportions are nearly same which alludes to effective startification
 - Asserting the test_data set iwth original banking test data confirms there is is modification.


 **Day 19 Establish a majority-class baseline**
 
 - Model has been construed to recoginze majority to establish
 base line performance
 - recall 1.0; precision 0.02;  accuracy 0.02    for card_payment_fee_charged intent only
 - Based on Model orientation and prediction accuracy is reasonable as model predicts majority category 38 samples correctly out of 2001.   
 