Overview:
* [General Backend Architecture](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design/#general-backend-architecture)
    * [API's](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#apis)
    * [User queries](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#user-queries)
    * [Version request](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#version-request)
    * [KML-file request](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#kml-file-request)
    * [Graphical illustration](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#grapihcal-illustration)
* [Error Handling](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#error-handling)
* [Adding new API's](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#adding-new-apis)
* [Adding new query_objects](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design#adding-new-query_objects)


## General Backend Architecture

### API's
Based on what the user is searching for, we use two different type of **API's** to fulfill the request:
* **OpenStreetMap** (OSM) for _places_ and _elevations_
* **HERE** for _routing_

The **NLP** is responsible for analyzing the user-query and informing the **BACKEND** what type of query we are dealing with. This kind of information is stored in the query_object and for now, we use the values "place", "elevation" and "route". The **BACKEND** then decides via the `backend.helpers.ApiSelectionHelper`, for what `query_object` which **API** should be used.

### User queries
URL = `.../backend/user_query?query="..."`
1. The **BACKEND** receives the _query_ as `String` from **FRONTEND**.
2. This _query_ is prepared and then sent to **NLP** via the `NlpClient`.
3. We receive an JSON as `String` in return and map this into a `NlpQueryResponse`.
4. The response is sent further to the `ApiController` which calls the `ApiSelectionHelper`.
5. Depending on the value of the key `query_object` in the `NlPQueryResponse` it will decide, which **API** to call.
6. After that decision, we will build the **API-Call-URL** from the given `NlpQueryResponse` and call the **API**. For further details regarding the **API-calls**, please take a look here: [HERE-API-Specifics](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics) and here: [OSM-API-Specifics](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/OSM-API-Specifics)
7. All **API-responses** will be of type `ApiResult` and stored as a `List<ApiResult>` in `ResultResponse`.
8. The **BACKEND** will now generate a **KML-file** containing this results and store them in `app/kml_files`. Also we will add the name of the generated file to the `ResultResponse` for later downloading.
9. We answer the **FRONTEND** by sending the `ResultResponse`.

### Version request
URL = `.../backend/version`
1. The **BACKEND** receives the request from **FRONTEND**.
2. We call the **NLP** via the `NlpClient` for the current **NLP-version**.
3. We send both versions (form **BACKEND** and **NLP**) as `VersionResponse` back to **FRONTEND**.

### KML-file request
URL = `.../backend/kml?filename="..."`
1. The **BACKEND** receives the request from **FRONTEND**.
2. We search for the requested file and sent it as `ResponseEntity<ByteArrayResource>` back to **FRONTEND**.

### Grapihcal illustration:
[[https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/backend_architecture.png]]

## Error Handling
When dealing with an internal error, the BACKEND will send an ErrorResponse (as JSON) to FRONTEND containing an Error:
```Java
package com.example.backend.data.http;

public class Error {
    final String type;
    final String message;
    final String trace;
}
```
The Backend has several types of Error to be logged out and send to Frontend:
* **UnknownQueryObjectException** When the `query_object` in `NlpQueryResponse` coming from **NLP** is not defined.
* **NoPreferredApiFoundException** When based on the `NlpQueryResponse` selected **API** by the `ApiSelectionHelper` is not defined.
* **LocationNotFoundException** When `query_object="route"` but the **HERE API** cannot find any location defined in the `NlpQueryResponse.RouteAttributes` as `location_start` or `location_end`.
* **MissingLocationException** When `query_object="route"` but we could not extract from `NlpQueryResponse.RouteAttributes` which location to use for the destination of the route.
* **InvalidCalculationRequest** When the user is not searching for a specific route (A to B) but for a random calculated route with a minimum/maximum length. If the requested maximum route length is smaller than the requested minimum route length, this exception will be thrown. Also when we could not calculate a requested random route. More details [here](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics#random-route-calculation).

## Adding new API's
If you want to add a new API to the Backend, please take a look here:
[Adding a new API](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Adding-a-new-API)

## Adding new API's
If you want to add a new query_object ("type of user query" or "what the user actually wants"), please take a look here:
[Adding a new query object](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Adding-a-new-QUERY_OBJECT)