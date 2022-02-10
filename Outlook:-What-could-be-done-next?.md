## General
- Find user location and be able to us it as default (start/end) location
- Choose coordinate on map as (start/end) location
- add possibility to make the user input via voice in Frontend, add Speech-To-Text to NLP (or add a new component that makes STT before making NLP) ([#21](https://github.com/amosproj/amos2021ws01-geo-data-search/issues/21))
- in addition to the KML file, add link to see results in another application like HERE or Google Maps

## Backend and Frontend
- show details about the toll roads which are used for routes (e.g. all different costs listed)
- Send more information (heights of elevations, lengths of routes, travel duration for routes, whether a route contains a toll road and where) to Frontend, Frontend could show this in the detailed view
- prioritize result list

## NLP Component and Backend
- extract curve attributes from user request ([#241](https://github.com/amosproj/amos2021ws01-geo-data-search/issues/241)) and implement logic for requesting APIs (see [#212](https://github.com/amosproj/amos2021ws01-geo-data-search/issues/212)) ([#180](https://github.com/amosproj/amos2021ws01-geo-data-search/issues/180))
- extract speed limits (or whether there should not be a speed limit) from user query and implement logic for requesting APIs in Backend
- extract number of lanes from the user query implement logic for requesting APIs in Backend
- extract coordinates from user query and be able to send them to external APIs
- be able to search for "Straßensegmente" (maybe add new query_object for that task, see [Documentation](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Adding-a-new-QUERY_OBJECT) for that) and request external API
- extract minimum/maximum gradient of a route from the user request and implement the logic in Backend
- split `query_object` "place" into more specific query_objects (see [Documentation](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/Adding-a-new-QUERY_OBJECT))
- handle input "Berlin, Deutschland" as one location
- NLP _or_ Backend: log activities: which features are used most often?

## NLP Component
- provide suggestions to the user if the exactly query is not supported or can not be extracted (e.g. typos or suggestions for improvement of the user query) (This needs adjustment at least in Frontend)
- integrate online user queries to update our model and increase the performance

## Backend
- refine search results if multiple locations with the same name exists (if one requests "Berge in Berlin mit einer Höhe von mindestens 100m", elevations in Berlin, Germany and Berlin, USA are shown) (This might require changes in NLP too)
- set limit for the maximum number of KML files that are saved
- search for routes that lie in a specific height
- Refactoring (to add external APIs more easily)
- make config file for electric vehicles to specify specs, e.g. connector type (see [Backend Documentation for HERE API](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics#charging-stations-along-the-route)) 
- specify which car is used to provide the best suitable routes, because for some routes only trucks have to pay and not every charging station suits for all types of electric cars
- output a readable error message if an API key is unauthorized [#234](https://github.com/amosproj/amos2021ws01-geo-data-search/issues/234)

## Frontend
- show more informative errors