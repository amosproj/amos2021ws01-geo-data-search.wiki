## Problem Definition
Recognize if the user wants a specific feature within a query.
Besides the query object, location, and other attributes, our system is able to recognize a set of predefined features with binary output. So that in the end, we want to know if a feature is queried by the user or not, e.g. the user either wants to avoid toll roads or not. We decided not to handle this problem with our model because of performance reasons, more synthesizing training data leads to more risk of overfitting. We changed the scope from a machine learning problem to a classical one, called fuzzy search. For example, for charging stations, we have to search for that string in the user query and have to make sure that it is not negated, to make the decision that the user wants this feature. 

### Already Supported Feature:
1. charging stations
2. toll roads 

## Adding new Features

Using charging stations as an example this section shows how to add a new feature to the system. First of all, a list of words is needed, its entries correspond to the same meaning as charging stations. In our implementation, the list contains the following words: "charging", "ladestation", "etankstelle", "ladesäule", "stromtankstelle".  