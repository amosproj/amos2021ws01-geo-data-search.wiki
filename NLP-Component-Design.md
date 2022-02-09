# Software Architecture
Implementation overview of the NLP component showing the involved modules and their interaction: 
[[https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/nlp_component.png]]

## API
The NLP Component Provides an API that manages the communication with the backend. The documentation of the API gives you an overview of services the NLP component provides. In this section, we will focus on the core functionality of extracting the search parameter of an user query. After receiving a search request, the input is then analyzed by the NLP Component.

### API Documentation
The documentation for the API can be found at [http://127.0.0.1:4000/docs](http://127.0.0.1:4000/docs) if the Docker container "_nlp_" is running.

### API Logs
Logs are always output to the console. In addition to that there are log files in `src/nlp/src/api/logs` where all requests received and answers given by the NLP component are stored.

***


## Preprocessing
In this component, the raw text from the search request is normalized by the following operations:
1. Make all letters lowercase.
2. Lemmatization - converts a word to the base form. E.g., was ⇒ be
3. Stemming - convert a word to their word stem E.g., playing, plays, played ⇒ play

After that, the pre-cleaned texts are passed into the Search Entity Model.


## Search Entity Model
[[https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/custom_label_v_2.png]]

The Search Entity Model receives a search query as an input and tries to predict the specific search parameters from the input. In the figure above, one can see the visual output of the Search Entity Model. The colored framed words are the search parameters predicted by the model, which are called named entities. The word in the right corner of the colored frame indicates the specific class (label) to which the parameter (entity) belongs.

### Training Model
#### Data Set
As we want to have very case specific labels for Named Entity Recognition (NER), we have to generate our own training data instead of taking public data sets.
For this, we use [Chatette](https://github.com/SimGus/Chatette). Based on the custom grammar, this tool allows us to generate our dataset which consists of user search queries.

By the use of the natural language processing library [spaCy](https://github.com/explosion/spaCy), we can use one of their german pretrained models (see https://spacy.io/models for more information), to extract locations out of the user query. The advantage of these pretrained models are that they were trained on news or Wikipedia, s.t. they have a good performance on predefined labels like persons or locations.

#### Training
Moreover, spaCy allows to train custom entities by fitting a labeled training data set which we described in the Data Set section. We choosed to use our self-trained model for NER tasks only, as the previous mentioned pretrained models by spaCy are trained on a much larger data set than we are able to train. These pretrained models also have other features which we use for postprocessing.

#### Train Location Type for Routes  
As mentioned before, the pretrained model is able to label location which we can use for queries where a user is looking for places or elevations in a specific region. It appears quite differently if a user is looking for a route where start and destination are specified within the query. The predefined model can not differentiate between the type of location and give us the following output:

![](https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/route_query_pretrained_model.png)

So an additional logic is needed that specifies the type of the location. Therefore we added two new entities to our model, namely "end_location" which describes the destination and "start_location" which describes the starting point. We adapted our training data in a way that we labeled the specific location type in the route queries. After we trained our model, we noticed that our set of real locations(limited to 100 locations) in the training data is not enough to label unseen locations. So we proceeded as follows:
1. We replaced the locations in the training data with a fixed string, we used the string "location".
2. The string was labeled with the location type:
 
![](https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/route_query_locations_replaced.png)

3. The model was then trained with the new training data set 
4. For the prediction of a query the locations need to be found by the pretrained model and then replaced with the string "location"  
5. After the location type is predicted we replace the locations from the original query:

![](https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/route_query.png)

### Postprocessing
After NER has been performed, we iterate over the created tokens, looking for query object and and amounts which were specified. Amount tokens are compared with adjacent amount tokens, which allows missing information to be added if the tokens are compatible.


This is an example of our NLP Postprocessing:
![](https://github.com/amosproj/amos2021ws01-geo-data-search/blob/main/Documentation/images/nlp_postprocessing.png)
