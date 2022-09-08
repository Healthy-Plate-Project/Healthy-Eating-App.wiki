Here are the front end API calls currently setup and tested. You can find these in `client/src/utils/serverCalls.tsx`. You can find an example of these in `client/src/components/NavBar/NavBar.tsx`.

## `getRestaurants()`
Uses [Google Nearby Search](https://developers.google.com/maps/documentation/places/web-service/search-nearby) and returns an array of places based on the object passed into the function. This API call requires an object to be sent that needs the following key value pairs this call defaults to 'restaurants' as the type of places it returns:

  * `latitude: string` (example: `'40.4865496'`) - REQUIRED!!

  * `longitude: string` (example: `'-111.9164662'`) - REQUIRED!!

  * `keyword: string` (example: `'thai'`) - OPTIONAL - The text string on which to search, for example: "restaurant" or "123 Main Street". This must be a place name, address, or category of establishments. Any other types of input can generate errors and are not guaranteed to return valid results. The Google Places service will return candidate matches based on this string and order the results based on their perceived relevance.
Explicitly including location information using this parameter may conflict with the location, radius, and rankby parameters, causing unexpected results.
If this parameter is omitted, places with a business_status of CLOSED_TEMPORARILY or CLOSED_PERMANENTLY will not be returned.

  * `maxPrice: number` (example: `4`) - OPTIONAL - Restricts results to only those places within the specified range. Valid values range between 0 (most affordable) to 4 (most expensive), inclusive.

  * `minPrice: number` (example: `0`) - OPTIONAL - Restricts results to only those places within the specified range. Valid values range between 0 (most affordable) to 4 (most expensive), inclusive.

  * `openNow: boolean` (example: `true`) - OPTIONAL - Returns only those places that are open for business at the time the query is sent. Places that do not specify opening hours in the Google Places database will not be returned if you include this parameter in your query.

  * `radius: number` (example: `20000` or `convertMilesToMeters(15)`) - OPTIONAL - Defines the distance (in meters) within which to return place results. You may bias results to a specified circle by passing a `location` and a `radius` parameter. Doing so instructs the Places service to prefer showing results within that circle; results outside of the defined area may still be displayed. You can use the `convertMilesToMeters()` function directly in the object to make things simpler.

You need to put the function call and object prop into an awaited const variable, then you can access the incoming data or error message through that const variable. If you want the array with the actual data, use `.results`. For example: 
```
const getRestaurantsResults = await getRestaurants({
      latitude: '40.4865496',
      longitude: '-111.9164662',
      keyword: 'thai',
      maxPrice: 3,
      minPrice: 2,
      openNow: true,
      radius: convertMilesToMeters(10),
    })
console.log(getRestaurantsResults.results)
```
## `getRestaurant()`
Uses [Google Place Details](https://developers.google.com/maps/documentation/places/web-service/details) and returns an object of a single restaurant found by the `place_id` string value from the search results:

  * `place_id: string` (example: `'ChIJn58N1B9gUocRpAXOXPbFcOo'`) - REQUIRED!!

You need to put the function call and object prop into an awaited const variable, then you can access the incoming data or error message through that const variable. If you want the result object with the actual data, use `.result`. For example: 
```
const getRestaurantResults = await getRestaurant(
      'ChIJn58N1B9gUocRpAXOXPbFcOo'
    )
console.log(getRestaurantsResult.result)
```

## `saveRestaurant()`
Uses our own [MongoDB](https://cloud.mongodb.com/v2/62f402e5e98473412423b702#metrics/replicaSet/62f404225f54a96dbec10d6f/explorer/healthyDB/restaurants/find) to save restaurant data that we get from Google so we can attach reviews and other references to it. It returns an object of the data that was saved in the database. This API call requires an object to be sent that needs the following key value pairs to save in the database:

  * `place_id: string` (example: `'ChIJn58N1B9gUocRpAXOXPbFcOo'`) - REQUIRED!!

  * `restaurant_name: string` (example: `"Spitz - Sugarhouse - Mediterranean Restaurant"`) - REQUIRED!!

  * `latitude: string` (example: `'40.4865496'`) - REQUIRED!!

  * `longitude: string` (example: `'-111.9164662'`) - REQUIRED!!

  * `photo_reference: string` (example: `'AeJbb3dESBAOKIzYQNYFXMxTDbU-SnSMYo39XepyIRoB6w4SJ-VvF8Z3qqT8JyWZBl1-CuLBBA6Du2a5oR9V5hzbAVWJJ_X2uUkGki-OHuJVqu9J5E6z0LD4cNut7VHV-NDxJFgnsT3nk4jFr_QUZjGDmuAV4uhAx7vUb0vYMj2loiZYha-q'`) - OPTIONAL!!

You need to put the function call and object prop into an awaited const variable, then you can access the incoming data or error message through that const variable. For example: 
```
const saveRestaurantResults = await saveRestaurant({
      place_id: 'testID1',
      restaurant_name: 'testName',
      longitude: 'testLong',
      latitude: 'testLat',
      photo_reference: 'testPhoto',
    })
console.log(saveRestaurantResults)
```