The frontend is based on the Next.js React framework. It is a single page app (SPA), which is initially rendered on the server, before being passed to the client, which is responsible for rendering subsequent changes.

## UI

The UI is divided into two main sections: 

1. The left section focuses on the search query and the search results. The user can enter and submit a search query, which is then passed to the backend API, which processes the query with the help of the NLP component and finally returns a list of search results. While the search query is being processed, the frontend displays a spinner and prevents additional search queries. The results are listed below the search input. In case the server returns an error, or the frontend can't reach the backend server, an error message is displayed instead. In development mode, the frontend additionally displays the error trace.

2. The right section contains the map, which is rendered on the client side with the help of OpenStreetMap (OSM) and the Leaflet library. Initially, the map doesn't contain any markers. When the user makes a search request, the markers corresponding to the search results will be added to the map. The user will be able to click each marker to display the corresponding info including the name, type and exact coordinates of the node. The map supports zoom and panning.

Additionally, the app provides an about screen, which is accessible via the "About" link in the footer at the bottom on the left side of the app. The about screen is displayed via a popup on top the main web app UI, which fetches the current versions of all app components using the Backend API and displays them. 

## Technical Details

- The backend API is proxied by the frontend to `/api`, in order to prevent CORS issues and avoid exposing the backend to the user.  
- The frontend uses the Fetch API to make requests to the backend API. The search query is sent via a POST request with the `application/x-www-form-urlencoded` content type. 
- The search term and the search results are stored in a Jotai storage, which provides a flexible way for the search state to be used throughout the app, such as, to show the map markes on the map, without having to share the search state with visual components, leading to unnecessary re-renders, which could potentially cause perfomance degradation.
- The frontend styles are handled by the Tailwind CSS framework, which enables the use of utility classes to style the components, keeping the overall CSS footprint low. Browser compatibility is ensured by using autoprefixer to process the styles, while adding vendor prefixes to the styles.