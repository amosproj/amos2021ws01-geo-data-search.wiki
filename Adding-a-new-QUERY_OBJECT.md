This little documentation will help you to define a new _query_object_ in the **Backend**.

What do we need a _query_object_ for? The **NLP** evaluates the query that the user has entered in the **Frontend**. Based on this, the **NLP** tries to answer this question: What does the user want? A location (`query_object="place"`), a route (`query_object="route"`) or an elevation (`query_object="elevation"`)? Or even something else? In the latter case, the **NLP** would have to be adjusted accordingly. Let's call this new `query_object="example_query_object"`.

> Note: You should adjust the **NLP** first and make sure, the new _query_object_ will be forwarded to **Backend**. Otherwise the Backend-side-implementation of a new query_object will be useless. This page will not include an instruction for NLP-side-implemenation.

Second: Adjust the Backend:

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