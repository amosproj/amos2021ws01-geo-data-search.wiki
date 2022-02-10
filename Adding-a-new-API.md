Let's say, we use a new API called `NEW_API`. This is how we would add this to our **Backend:**

First question: When do you want to use this new API? The `backend.responses.NlpQueryResponse` is currently defined for three different types of `query_object`: **route**, **place** and **elevation**. If you want to use your new API for one of those three types of query, you can proceed with the next step _ApiType_. Otherwise, take a look here: [Adding a new QUERY_OBJECT](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Adding-a-new-QUERY_OBJECT)

> Note: In JSON we use the name `query_object` but in Java we will stick to `queryObject` due to Java naming conventions.

Now define your new API in the enumeration `helpers.ApiSelectionHelper.ApiType`:
```Java
public enum ApiType {
    OSM_API, HERE_API, NEW_API
}
```
Also add a new switch-case in the same class in this method (`QUERY_OBJECT_ROUTE`, `QUERY_OBJECT_ELEVATION`, `QUERY_OBJECT_PLACE` or a new one):
```Java
ApiType getApiPreference(NlpQueryResponse nlpQueryResponse){
    String queryObject = nlpQueryResponse.getQueryObject();
    switch (queryObject) {
        case ....
        case NlpQueryResponse.QUERY_OBJECT...:
            return ApiType.NEW_API;
        case ....
    ...
}
```
So now we teached **Backend** how to make a decision for your API given a predefined `queryObject`. It is time to start the API call.
Create a client-class for your API managing the actual API-call via the API-specific URL (documented in the API of your choosing) and the mapping into some kind of data structure. **HERE API** for instance is sending us an **JSON** as a **String** which is then mapped into an extra defined data structure via **GSON**. You could use something like this (example):
```Java
public void handleRequest(NlpQueryResponse nlpQueryResponse, List<ApiResult> result){
    String jsonResponseAsString = myNewApiCaller.getResponse(nlpQueryResponse);
    MyNewDataStructure response = new Gson().fromJson(jsonResponseAsString, MyNewDataStructure.class);
    response.addAllNewResultsToList(result);
}
```
_Hint: `myNewApiCaller.getResponse(query)` and `response.addAllNewResultsToList(List<ApiResult>)` are fictitious methods that should be created by yourself_

To forward the response to Frontend, the result-data-structure must implement the ApiResult-interface and be part of a `List<ApiResult>`:
```Java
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
Now add your own API-client-class to the constructor of `controllers.FrontendController` and also forward it to the `controllers.ApiController` in there:
```Java
public FrontendController(NlpClient nlpClient, OsmApiClient osmApiClient, HereApiRestService hereApiRestService, MyNewApi myNewApi) {
    this.nlpClient = nlpClient;
    this.apiController = new ApiController(osmApiClient, hereApiRestService, myNewApi);
}
```
In `controllers.ApiController`, edit the constructor and add a new if-else-condition in this method:
```Java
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

A little advice at the end: The `NlpQueryResponse` contains all relevant data of the query entered by the user. Your MyNewApi-class should build the proper API-calling-URL (as documented in the API itself) from the informations given in the `NlpQueryResponse`.