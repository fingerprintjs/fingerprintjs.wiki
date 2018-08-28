Fingerprint2's constructor accepts an optional argument used to configure the Fingerprint2 instance:

```js
new Fingerprint2({swfPath: '/assets/FontList.swf', excludeUserAgent: true})
```

## `swfContainerId`
Specifies the dom element ID to be used for swf embedding

## `swfPath`
Specifies the path to the FontList.swf

## `userDefinedFonts`
Specifies an array of user-defined fonts to increase font fingerprint entropy.

While hundreds of the most popular fonts are included in the extended font list, you may wish to increase the entropy of the font fingerprint by specifying the `userDefinedFonts` option as an array of font names, **but make sure to call the Fingerprint function after the page load, and not before**, otherwise font detection might not work properly and in a result returned hash might be different every time you reloaded the page.

```js
new Fingerprint2({
  userDefinedFonts: ["Nimbus Mono", "Junicode", "Presto"]
}).get(function(result, components) {
  console.log(result)
})
```

## `detectScreenOrientation` (default: true)

## `sortPluginsFor` (default: `[/palemoon/i]`)

Some browsers randomise plugin order. You can give a list of user agent regexes for which plugins should be sorted.

## `preprocessor`

Function that is called with each component value that may be used to modify component values before computing the fingerprint. For example: strip browser version from user agent.

```js
new Fingerprint2({
  preprocessor: function(key, value) {
    if (key == "user_agent") {
      var parser = new UAParser(value); // https://github.com/faisalman/ua-parser-js
      var userAgentMinusVersion = parser.getOS().name + ' ' + parser.getBrowser().name
      return userAgentMinusVersion
    } else {
      return value
    }
  }
}).get(function(result, components) {
  // user_agent component will contain string processed with our function. For example: Windows Chrome
  console.log(result, components)
});
```

## `customFunction` 

`customFunction` option concatinates the current keys with the `customFunction` output. The key of the component will be set to `custom`.  For example: add ip value to keys

``` js
new Fingerprint2({
  customFunction: function() {
    return '172.0.0.1'
  }
}).get(function(result, components) {
  // component with 'custom' key will contain '172.0.0.1'
  console.log(result, components)
});
```

### `customKey`

`customKey` option allows you to change the key of the component. customKey must be string

``` js
new Fingerprint2({
  customFunction: function() {
    return '172.0.0.1'
  },
  customKey: 'ip'
}).get(function(result, components) {
  // component with 'ip' key will contain '172.0.0.1'
  console.log(result, components)
});
```

## `extendedJsFonts`

By default, JS font detection will only detect up to 65 installed fonts. If you want to improve the font detection, you can pass `extendedJsFonts: true` option. This will increase the number of detectable fonts to ~500.

On my machine (MBP 2013 Core i5) + Chrome 46 the default FP process takes about 80-100ms. If you use `extendedJsFonts` option this time will increase up to 2000ms (cold font cache). This option can incur even more overhead on mobile Firefox browsers, which is much slower in font detection, so use it with caution on mobile devices.

To speed up fingerprint computation, you can exclude font detection (~ 40ms), canvas fingerprint (~ 10ms),  WebGL fingerprint (~ 35 ms), and Audio fingerprint (~30 ms).

## `excludeUserAgent`
User agent should not take part in FP calculation (https://developer.mozilla.org/en-US/docs/Web/API/NavigatorID/userAgent)

## `excludeLanguage`
Exclude browser language (https://developer.mozilla.org/en-US/docs/Web/API/NavigatorLanguage/language)
    
## `excludeColorDepth`

Exclude color depth (https://developer.mozilla.org/en-US/docs/Web/API/Screen/colorDepth)

## `excludeScreenResolution`
Exclude screen resolution

## `excludeAvailableScreenResolution`
Exclude available screen resolution

## `excludeTimezoneOffset`
Exclude user time zone offset

## `excludeTimezone`
Exclude user time zone

## `excludeSessionStorage`
Exclude user browser support of session storage

## `excludeIndexedDB`
Exclude user browser support of IndexedDB

## `excludeAddBehavior`
Exclude IE specific 'AddBehavior' method detection

## `excludeOpenDatabase`
Exclude user browser support of OpenDatabase

## `excludeCpuClass`
Exclude detection of CPU class

## `excludePlatform`
Exclude detection of OS platform

## `excludeDoNotTrack` (default: true)

DNT may be different in incognito from non-incognito mode, and we can't detect incognito mode. This is way it's disabled by default.

## `excludeCanvas`
Skip canvas fingerprinting entirely (you will most likely not need to set this to true)

## `excludeWebGL`
Skip WebGL fingerprinting

## `excludeAdBlock`
Skip AdBlock detection

## `excludeHasLiedLanguages`
Skip check if user is trying to hide his browser language

## `excludeHasLiedResolution`
Skip check if user is trying to hide his screen resolution

## `excludeHasLiedOs`
Skip check if user is trying to hide his OS info

## `excludeHasLiedBrowser`
Skip check if user is trying to hide his browser information

## `excludeEnumerateDevices`

Skip `MediaDevices.enumerateDevices` based device list

## Flash font enumeration / `excludeJsFonts`

Flash font enumeration is disabled by default. JS code is used by default to get the list of available fonts.

The reason for this  is that Flash will not work in incognito mode.

However, you can make the library to use Flash when detecting the fonts
with:

```js
excludeJsFonts: true
```
option.

To use Flash font enumeration, make sure you have swfobject available. If you don't, the library will skip the Flash part entirely.

## `excludeFlashFonts`
When used with `excludeJsFonts: true`, skip font detection with Flash, i.e. skip font detection altogether.

## `excludePlugins`
Skip plugin enumeration/detection

## `excludeIEPlugins`
Skip IE plugin enumeration/detection

## `excludeTouchSupport`
Skip touch screen specific info fingerprinting

## `excludePixelRatio` (default: true)

Device pixel ratio may change with browser zoom levels, and it's impossible to recognize browser zoom levels, that's why it's disabled by default.

## `excludeHardwareConcurrency`
Skip hardware concurrency

## `excludeWebGLVendorAndRenderer`
Skip detection of the graphic driver via WebGL API

## `excludeDeviceMemory`
Skip device memory detection

## `excludeAudio`
Skip audio fingerprinting 

## `excludeAudioIOS11` (default: true)

iOS 11 prevents audio fingerprinting unless started from a user interaction (screen tap), preventing the fingerprinting process from finishing. If you're sure you start fingerprinting from a user interaction event handler, you may enable audio fingerprinting on iOS 11.