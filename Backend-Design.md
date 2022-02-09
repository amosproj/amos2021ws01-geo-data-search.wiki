Summary:


[[https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/backend_architecture.png]]


1. The BACKEND receives a first query from FRONTEND.
2. This query will be send directly unmodified to the NLP.
3. The NLP responds with a JSON file which will be mapped into a predefined data structure holding all necessary informations out of the query.
4. From this point on it will be the task of the BACKEND to use this data structure in order to achieve satisfactory results for the user in the queried databases. For this we are (as of today) addressing two APIs: OpenStreetMap and HERE.
5. When the query contains the wish for routing, the HERE API will be chosen. Otherwise we use OSM API.
> 5.1. Routing can be specified further: Charging Stations along the way or the avoidance of toll roads.
6. The chosen API sends us a response as JSON, which in turn is mapped in a data structure specially defined for this API.
7. The data is then prepared for the FRONTEND and forwarded to it.
7.1. When Routing including charging stations was chosen, the Frontend will receive the locations of all selected charging stations along the way.