## Problem Definition
The goal is to recognize if the user wants a specific feature within a query.
Besides the query object, location, and other attributes, our system is able to recognize a set of predefined features with binary output. So that in the end, we want to know if a feature is queried by the user or not, e.g. the user either wants to avoid toll roads or not. We decided not to handle this problem with our model because of performance reasons, more synthesizing training data leads to more risk of overfitting. We changed the scope from a machine learning problem to a classical one, called fuzzy search. For example, for charging stations, we have to search for that string in the user query and have to make sure that it is not negated, to make the decision that the user wants this feature. 

### Already Supported Feature:
1. charging stations
2. toll roads 

## Adding new Features

Using charging stations as an example, this section shows how to add a new feature to the system. 
First of all, a list of words is needed, its entries correspond to the same meaning as charging stations. In our implementation, the list is named "charging_stations" and contains the following words: "charging", "ladestation", "etankstelle", "ladesäule", "stromtankstelle". This list needs to be added as an alias to `src/nlp/src/models/data/chatette-slots/aliases.chatette`:
```
~[charging_station]
    charging
    ladestation
    etankstelle
    ladesäule
    stromtankstelle
```

There is another [example for an aliases.chatette file](https://github.com/SimGus/Chatette/wiki/Illustrative-examples#template-files) in the [Chatette-Wiki](https://github.com/SimGus/Chatette/wiki). Only simple syntax should be used for feature aliases as there is no complete chatette file reader implemented.

The next steps need to be done in `src/nlp/src/api/string_interpreter.py`. There, the Query class gets a new attribute where the result is saved. 

The synonyms are fetched from the .chatette file we added before via the `get_alias_synonyms()` function and saved in an array:

```python
charging_station_synonyms = get_alias_synonyms(title="charging_station")["charging_station"]
```
In a further step, the synonyms list is added to the `check_feature()` function, so an if-clause needs to be added:  
```python
feature_synonyms = []
# get the specific synonyms list
if feature == "charging_station":
   feature_synonyms = charging_station_synonyms       <--- add here 
elif feature == "toll_road":
   feature_synonyms = toll_road_synonyms
```

The last step is to call the previous adapted function in the `get_query()` function, check the result and save it in the query attribute we added in the first step:
```python
if check_feature(ner_tokens, "charging_station"):
   result.route_attributes.charging_stations = True
```