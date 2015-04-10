The [Cordova plugin architecture](http://docs.phonegap.com/en/4.0.0/guide_hybrid_plugins_index.md.html) allows the Cordova app to issue Javascript commands that get passed across to the native platform. Typically, these plugins have been used to expose native functionality to the web pages that make up the Cordova app.

In the case of CASA, we envision the use of the CASA storefront as:

1. User navigating in the Corvoda dashboard launches the CASA storefront to pick an app.
2. The user searches through the CASA storefront and finds an app s/he wishes to add.
3. The CASA storefront calls a Javascript function that calls a Cordova plugin.
4. When the Cordova plugin gets the CASA message, it closes the storefront and returns to the Cordova dashboard.

On the CASA storefront side, there are two endpoints that matter:

1. `/mobile/cordova/launch` is the URL that the user should be sent to from Cordova. This informs the CASA storefront that, when the user clicks "Add" for an app, it should call the Cordova plugin with the selected app data.
2. `/mobile/cordova/exec/(:id)` is the URL where the actual Cordova plugin invocation is called, passing details about the app defined by `:id` to the Cordova plugin.

The `exec` endpoint makes the following call:

```js
  cordova.exec(function(){
      // no-op callback (app should close web view)
    }, function(error){
      // no-op errback (app should close web view)
    },
    'CasaAppHandler',
    'add',
    [
        "{\"title\":\"Some University Mobile App\",\"uri\":\"http://m.example.edu\",\"icon\":\"http://m.example.edu/appicon.png\"}"
    ]
  );
```

If Android and iOS native apps are available for the app too, the `exec` endpoint call will include additional data:

```js
  cordova.exec(function(){
      // no-op callback (app should close web view)
    }, function(error){
      // no-op errback (app should close web view)
    },
    'CasaAppHandler',
    'add',
    [
        "{\"title\":\"Some University Mobile App\",\"uri\":\"http://m.example.edu\",\"icon\":\"http://m.example.edu/appicon.png\",\"ios\":{\"id\":\"1111111\",\"scheme\":\"someeduapp\"},\"android\":{\"package\":\"someeduapppackage\",\"scheme\":\"someeduapp\"}}"
    ]
  );
```

In all cases, the `cordova.exec` call is to the `CasaAppHandler` service's `add` action with a single argument. This single argument is a JSON string of the app data that should be used by the Cordova app.

Documentation about writing the native interfaces to support this can be found [here in the Cordova documentation](http://docs.phonegap.com/en/4.0.0/guide_hybrid_plugins_index.md.html#Plugin%20Development%20Guide_native_interfaces).