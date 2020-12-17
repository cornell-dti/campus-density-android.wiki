Key Explanations
-
### Folders
* [Data](https://github.com/cornell-dti/campus-density-android/tree/master/Density/app/src/main/java/org/cornelldti/density/density/data): where we make our models for the application's data structure.
* [Facilities](https://github.com/cornell-dti/campus-density-android/tree/master/Density/app/src/main/java/org/cornelldti/density/density/facilities): location of all classes related to the main page.
* [FacilityDetail](https://github.com/cornell-dti/campus-density-android/tree/master/Density/app/src/main/java/org/cornelldti/density/density/facilitydetail): location of all classes related to the individual facility page.
* [Network](https://github.com/cornell-dti/campus-density-android/tree/master/Density/app/src/main/java/org/cornelldti/density/density/network):
folder with all networking functionality in the app.
* [Util](https://github.com/cornell-dti/campus-density-android/tree/master/Density/app/src/main/java/org/cornelldti/density/density/util):
folder with miscellaneous helper or utility classes. For instance, [FluxUtil](https://github.com/cornell-dti/campus-density-android/blob/master/Density/app/src/main/java/org/cornelldti/density/density/util/FluxUtil.kt) defines many important helper functions.

### Files
* [BaseActivity](https://github.com/cornell-dti/campus-density-android/blob/master/Density/app/src/main/java/org/cornelldti/density/density/BaseActivity.kt):
the main activity that mainly checks for user authorization. This class is extended by other activities.
* [API](https://github.com/cornell-dti/campus-density-android/blob/master/Density/app/src/main/java/org/cornelldti/density/density/network/API.kt): a class that handles making the API requests. The functions of this class are from certain pages. <br> For example, the facilities page calls the [fetchFacilities](https://github.com/cornell-dti/campus-density-android/blob/0b3907ed68972e3b16985c1e82e0330a79240e12/Density/app/src/main/java/org/cornelldti/density/density/network/API.kt#L25) function from the API class.
* [Endpoints](https://github.com/cornell-dti/campus-density-android/blob/master/Density/app/src/main/java/org/cornelldti/density/density/network/Endpoints.kt):
a class that stores all the needed API endpoint URLs.
* [FireBase](https://github.com/cornell-dti/campus-density-android/blob/master/Density/app/src/main/java/org/cornelldti/density/density/network/Firebase.kt):
a class that handles the app's interaction with Firebase and authorizing users.
* [JsonParser](https://github.com/cornell-dti/campus-density-android/blob/master/Density/app/src/main/java/org/cornelldti/density/density/network/JsonParser.kt):
a class with functions that parse & reorganize API responses into data structures that are easier to work with.


Overview
- 
```
density
     |
      --- data
     |      |
     |       --- FacilityClass
     |      |
     |       --- MenuClass
     |      |
     |       --- OperatingHours
     |
      --- facilities
     |      |
     |       --- FacilitiesActivity
     |      |
     |       --- FacilitiesListAdapter
     |
      --- facilitydetail
     |      |
     |       --- FacilityInfoPage
     |      |
     |       --- MenuListAdapter
     |      |
     |       --- feedback
     |            |
     |             --- FeedbackDialogFragment
     |            |
     |             --- FeedbackFragments (5 files)
     |            |
     |             --- FeedbackStateAdapter
     |
      --- network
     |      |
     |       --- API
     |      |
     |       --- Endpoints
     |      |
     |       --- Firebase
     |      |
     |       --- JsonParser
     |
      --- util
     |      |
     |       --- FluxUtil
     |      |
     |       --- ValueFormatter
     |
      --- colorbarutil
            |
             --- ColorBarChartRenderer
            |
             --- ColorBarDataSet
            |
             --- ColorBarMarkerView
```