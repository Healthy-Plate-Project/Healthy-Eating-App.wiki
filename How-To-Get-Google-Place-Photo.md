Use the [Google Place Photos](https://developers.google.com/maps/documentation/places/web-service/photos). The `Photo.tsx` file exists for this. No need to make an API call, just use the `<GooglePhoto>` element like you would an `<img>` element in your jsx code. You will need to pass at minimum the `photo_reference` prop through. You can also optionally pass `max_height`(a string that is a number between 1 and 1600), `max_width`(a string that is a number between 1 and 1600) and/or `alt` props through as well. 

You get the `photo_reference` string from any Google Places API call response data. Here is an example of it:
```
AeJbb3c-bgyYnUUax8v4YhTdizGrze2zoTIi1t8p624sCqGNL5miCczS2411Vtwmk6TOanPRSuMI7v0TNA9nqAUgO5jd-TzceKD2w7winlJ7yaKlqZ1dCnfcJP9Qi6RqOAcrcYZpQbjx4aIveUeSQ5tCqMaQFFSn7pYiyH21bldC_oB75p50
```

Here is an example of the `<GooglePhoto>` element:
```
<GooglePhoto
   photo_reference={photo_reference}
   max_height="500"
   max_width="500"
   alt="Test Photo"
></GooglePhoto>
```

By default it uses a test file to save on Google API calls being made on our account. To turn this off and to use real photos from Google, change the `exports.testAPI = true;` in `index.js` in the `server` directory to `false`. 

!!!! Please make sure to change back to `true` after testing so that it stays `true` in the `develop` branch !!!!!!