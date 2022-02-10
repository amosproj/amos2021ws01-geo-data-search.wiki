This little documentation will help you to define a new _query_object_ in the **Backend**.

What do we need a _query_object_ for? The **NLP** evaluates the query that the user has entered in the **Frontend**. Based on this, the **NLP** tries to answer this question: What does the user want? A location (`query_object="place"`), a route (`query_object="route"`) or an elevation (`query_object="elevation"`)? Or even something else? In the latter case, the **NLP** would have to be adjusted accordingly.

> Note: You should adjust the **NLP** first and make sure, the new _query_object_ will be forwarded to **Backend**. Otherwise the Backend-side-implementation of a new query_object will be useless.

# First: Adjust the NLP Component
The example for adding a new `query_object` to the NLP Component will assume, that we want to add a `query_object` called "restaurants", while the Backend documentation uses another name.

 1. Add your `query_object` to `src/nlp/src/models/data/chatette_slots/queryObject.chatette` (see [current version on main branch](https://raw.githubusercontent.com/amosproj/amos2021ws01-geo-data-search/main/src/nlp/src/models/data/chatette-slots/queryObject.chatette) for reference).

```
@[&queryObject#restaurants]
    Restaurant
```

The name of the query_object is defined after the '#' and must be lower case. It is also required to have **at least one** example (which is the second line in the example above), add a new line for each synonym you want to have mapped to 'restaurant', e.g. 'Einkehrmöglichkeit', 'Lokal', 'Diner', 'Gasthof':
```
@[&queryObject#restaurants]
    Restaurant
    Einkehrmöglichkeit
    Lokal
    Diner
    Gasthof
```
> A synonym should not be used twice for different query_objects!  

See examples for entity/slot definitions in [slots/cities.chatette (scroll down)](https://github.com/SimGus/Chatette/wiki/Illustrative-examples#template-files) in the [Chatette-Wiki](https://github.com/SimGus/Chatette/wiki). Only simple syntax should be used for query_objects as there is no complete chatette file reader implemented in this project.


2. (optional):

2.1. Add sentences for more training data to `src/nlp/src/models/data/chatette-test-01.chatette`, e.g.
```
%[restaurant-search](10)
    [Finde?] [griechische|japanische] @[queryObject#restaurants] in @[region]
    Wo in @[region] kann ich eine[n?] @[queryObject#restaurants] finden?
```
Choose a number of sentences that should be generated (here, Chatette will generate 10 sentences from this request). See [current version on main branch](https://raw.githubusercontent.com/amosproj/amos2021ws01-geo-data-search/main/src/nlp/src/models/data/chatette-test-01.chatette) to add some sentences for the test dataset too.

2.2. Delete output folder (`src/nlp/src/models/data/output`)

2.3. Delete currently used model by deleting the training folder (`src/nlp/src/models/training`)

2.4. Generate new dataset and train a new model

Either rebuild the docker container or run the `src/nlp/src/main.py` script with Python3. 



# Second: Adjust the Backend
From now on, the new query_object is called `query_object="example_query_object"`.

Define a new field `query_object` in `backend.responses.NlpQueryResponse`:
```Java
public class NlpQueryResponse{

    public static final String QUERY_OBJECT_NEW = "example_query_object";

    ...
}
```


You also have to adjust which API should be used when receiving such an _query_object_ from **NLP**. Take a look into the `helpers.ApiSelectionHelper`:

We have implemented a method, which will decide on which API to use based on the type of query entered by the user:
```Java
    public static ApiType getApiPreference(NlpQueryResponse nlpQueryResponse) throws UnknownQueryObjectException {
        String queryObject = nlpQueryResponse.getQueryObject();
        switch (queryObject) {
            case NlpQueryResponse.QUERY_OBJECT_ROUTE:
                return ApiType.HERE_API;
            case NlpQueryResponse.QUERY_OBJECT_ELEVATION:
                return ApiType.OSM_API;
            case NlpQueryResponse.QUERY_OBJECT_PLACE:
                return ApiType.OSM_API;
            case NlpQueryResponse.QUERY_OBJECT_NEW:
                return ApiType... // here it's your turn to decide
            default:
                throw new UnknownQueryObjectException("Query object \"" + queryObject + "\" is unknown! No decision possible, on which API to use!");
        }
    }
```

In case you want an own API to be selected, please take a look into this documentation: [Adding a new API](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Adding-a-new-API).