_Let's say, we use an API called `NEW_API`. This is how we would add this to our backend:_

First question: When do you want to use this new API? The `NlpQueryResponse` is currently defined for three different types of `query_object`: **route**, **place** and **elevation**. If you want to use your new API for one of those three types of query, you can proceed with the next step _ApiType_. Otherwise, define a new `query_object` in `NlpQueryResponse`:

`public static final String QUERY_OBJECT_NEW = "example_query_object";`

**IMPORTANT:** This assumes that the NLP already recognizes such an query_object and responds with `query_object = example_query_object` in this case.

Now define your new API in the enumeration `ApiSelectionHelper.ApiType`:
```
public enum ApiType {
    OSM_API, HERE_API, NEW_API
}
```
Also add a new switch-case in the same class in this method (use your new query_object or one of the already existing ones):
```
ApiType getApiPreference(NlpQueryResponse nlpQueryResponse){
    String queryObject = nlpQueryResponse.getQueryObject();
    switch (queryObject) {
        case ....
        case NlpQueryResponse.QUERY_OBJECT_NEW: // if you use a new query_object
            return ApiType.NEW_API;
        case ....
    ...
}
```
So we teached backend how to make a decision for your API given a predefined `query_object`. It is time to start the API call.
Create a client-class for your API managing the actual API-call via the API-specific query (documented in the API of your choosing) and the mapping into some kind of data structure. HERE API for instance, is sending us an JSON as a String which is then mapped into an extra defined data structure via GSON. You can use something like this:

`MyNewDataStructure response = new Gson().fromJson(jsonResponseAsString, MyNewDataStructure.class);`

To forward the response to Frontend, the result-data-structure must implement the ApiResult-interface:
```
public interface ApiResult {
    String getType();
    void setType(String type);
    int getId();
    String getLat();
    String getLon();
    String getName();
    String getPolyline();
    String getApi();
}
```
Your result or results should be added to a List<ApiResult>. Now add your API-client-class to the FrontendController-constructor and also forward it to the ApiController in there:
```
public FrontendController(NlpClient nlpClient, OsmApiClient osmApiClient, HereApiRestService hereApiRestService, MyNewApi myNewApi) {
    this.nlpClient = nlpClient;
    this.apiController = new ApiController(osmApiClient, hereApiRestService, myNewApi);
}
```
In the ApiController-class, edit the constructor and add a new if-else-condition in this method:
```
private final MyNewApi myNewApi;

public ApiController(OsmApiClient osmApiClient, HereApiRestService hereApiRestService, MyNewApi myNewApi) {
    this.osmApiClient = osmApiClient;
    this.hereApiRestService = hereApiRestService;
    this.myNewApi = myNewApi;
}

public List<ApiResult> querySearch(NlpQueryResponse nlpQueryResponse){
    ApiType preferredApi = ApiSelectionHelper.getApiPreference(nlpQueryResponse);
    List<ApiResult> result = new ArrayList<>();
    if(...){
        ...
    else if(preferredApi == ApiType.NEW_API){
        logger.info("Based on the query_object \"" + nlpQueryResponse.getQueryObject() + "\", NEW API will now handle the request.");
        myNewApi.handleRequest(nlpQueryResponse, result);
    }else{
        ...
    }
    ...
}
```
The `List<ApiResult> result` shall contain all of your results. It will then be forwarded to Frontend. You are done. Just in case you modified the `ApiResult`, make sure to make changes in both `ResultResponse.toString()`-methods and in the `KML` class for proper KML-File generation and saving.