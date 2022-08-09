Here are the front end API calls currently setup and tested. You can find these in `client/src/utils/serverCalls.tsx`

- `getRestaurants()`: uses [Google Nearby Search](https://developers.google.com/maps/documentation/places/web-service/search-nearby) and returns an array of places based on the object passed into the function. This API call requires an object to be sent that needs the following key value pairs:

  * `latitude: string` (example: `'40.4865496'`) - REQUIRED!!

  * `longitude: string` (example: `'-111.9164662'`) - REQUIRED!!

  * `keyword: string` (example: `'thai'`) - OPTIONAL - The text string on which to search, for example: "restaurant" or "123 Main Street". This must be a place name, address, or category of establishments. Any other types of input can generate errors and are not guaranteed to return valid results. The Google Places service will return candidate matches based on this string and order the results based on their perceived relevance.
Explicitly including location information using this parameter may conflict with the location, radius, and rankby parameters, causing unexpected results.
If this parameter is omitted, places with a business_status of CLOSED_TEMPORARILY or CLOSED_PERMANENTLY will not be returned.

  * `maxPrice: number` (example: `4`) - OPTIONAL - Restricts results to only those places within the specified range. Valid values range between 0 (most affordable) to 4 (most expensive), inclusive.

  * `minPrice: number` (example: `0`) - OPTIONAL - Restricts results to only those places within the specified range. Valid values range between 0 (most affordable) to 4 (most expensive), inclusive.

  * `openNow: boolean` (example: `true`) - OPTIONAL - Returns only those places that are open for business at the time the query is sent. Places that do not specify opening hours in the Google Places database will not be returned if you include this parameter in your query.

  * `radius: number` (example: `20000`) - OPTIONAL - Defines the distance (in meters) within which to return place results. You may bias results to a specified circle by passing a `location` and a `radius` parameter. Doing so instructs the Places service to prefer showing results within that circle; results outside of the defined area may still be displayed.

  * `rankByDistance: boolean` (example: `true`) - OPTIONAL - Specifies the order in which results are listed. Possible values are:

      - `false` (default). This option sorts results based on their importance. Ranking will favor prominent places within the set radius over nearby places that match but that are less prominent. Prominence can be affected by a place's ranking in Google's index, global popularity, and other factors. When prominence is specified, the radius parameter is required.
      - `true` This option biases search results in ascending order by their distance from the specified location. When distance is specified, one or more of keyword, name, or type is required and radius is disallowed.