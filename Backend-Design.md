# Backend
Overview:
* [General Backend Architecture](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design/#general-backend-architecture)
** [General Backend Architecture](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Backend-Design/#general-backend-architecture)

## General Backend Architecture

### User queries from **FRONTEND** to **BACKEND** via `.../backend/user_query?query="..."`
1. The **BACKEND** receives the _query_ as `String` from **FRONTEND**.
2. This _query_ is prepared and then sent to **NLP** via the `NlpClient`.
3. We receive an JSON as `String` in return and map this into a `NlpQueryResponse`.
4. The response is sent further to the `ApiController` which calls the `ApiSelectionHelper`.
5. Depending on the value of the key `query_object` in the `NlPQueryResponse` it will decide, which **API** to call.
6. After that decision, we will build the **API-Call-URL** from the given `NlpQueryResponse` and call the **API**. For further details regarding the **API-calls**, please take a look here: [HERE-API-Specifics](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics) and here: [OSM-API-Specifics](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/OSM-API-Specifics)
7. All **API-responses** will be of type `ApiResult` and stored as a `List<ApiResult>` in `ResultResponse`.
8. The **BACKEND** will now generate a **KML-file** containing this results and store them in `app/kml_files`. Also we will add the name of the generated file to the `ResultResponse` for later downloading.
9. We answer the **FRONTEND** by sending the `ResultResponse`.

### Version request from **FRONTEND** to **BACKEND** via `.../backend/version`
1. The **BACKEND** receives the request from **FRONTEND**.
2. We call the **NLP** via the `NlpClient` for the current **NLP-version**.
3. We send both versions (form **BACKEND** and **NLP**) as `VersionResponse` back to **FRONTEND**.

### KML-file-Download request from **FRONTEND** to **BACKEND** via `.../backend/kml?filename="..."`
1. The **BACKEND** receives the request from **FRONTEND**.
2. We search for the requested file and sent it as `ResponseEntity<ByteArrayResource>` back to **FRONTEND**.

### Grapihcal illustration:
[[https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/backend_architecture.png]]


