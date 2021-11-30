Summary:

1. The BACKEND receives a first query from FRONTEND.
2. This query will be send directly unmodified to the NLP.
3. The NLP responds with a JSON file which will be mapped into a predefined data structure holding all necessary informations out of the query.
4. From this point on it will be the task of the BACKEND to use this data structure in order to achieve satisfactory results for the user in the queried databases. For this we are (as of today) addressing two APIs: OpenStreetMap and HERE.
5. Both send us a response as JSON, which in turn is mapped in a data structure specially defined for this purpose.
6. The data is then prepared for the FRONTEND and forwarded to it.