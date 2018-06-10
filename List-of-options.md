Fingerprint2's constructor accepts an optional argument used to configure the Fingerprint2 instance:

    new Fingerprint2({...}).get()

A list of options, and their descriptions, are listed below:

    const options = {
        swfContainerId: '',
        swfPath: '',
        userDefinedFonts: [],
        excludeUserAgent: true,
        excludeLanguage: true,
        excludeColorDepth: true,
        excludeScreenResolution: true,
        excludeAvailableScreenResolution: true,
        excludeTimezoneOffset: true,
        excludeSessionStorage: true,
        excludeIndexedDB: true,
        excludeAddBehavior: true,
        excludeOpenDatabase: true,
        excludeCpuClass: true,
        excludePlatform: true,
        excludeDoNotTrack: true,
        excludeCanvas: true,
        excludeAudioFP: true,
        excludeWebGL: true,
        excludeAdBlock: true,
        excludeHasLiedLanguages: true,
        excludeHasLiedResolution: true,
        excludeHasLiedOs: true,
        excludeHasLiedBrowser: true,
        excludeJsFonts: true,
        excludeFlashFonts: true,
        excludePlugins: true,
        excludeIEPlugins: true,
        excludeTouchSupport: true,
        excludePixelRatio: true,
        excludeHardwareConcurrency: true,
        excludeWebGLVendorAndRenderer: true,
        excludeDeviceMemory: true,
    }

## `swfContainerId`
Specifies the dom element ID to be used for swf embedding

## `swfPath`
Specifies the path to the FontList.swf

## `userDefinedFonts`
Specifies an array of user-defined fonts to increase font fingerprint entropy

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
Excluse user time zone offset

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

## `excludeDoNotTrack`
Exclude is DoNotTrack set

## `excludeCanvas`
Skip canvas fingerprinting entirely (you will most likely not need to set this to true)

## `excludeAudioFP`
Skip audio fingerprinting 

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

## `excludeJsFonts`
Skip font detection with CSS "side channel"

## `excludeFlashFonts`
Skip font detection with Flash (disabled by default)

## `excludePlugins`
Skip plugin enumeration/detection

## `excludeIEPlugins`
Skip IE plugin enumeration/detection

## `excludeTouchSupport`
Skip touch screen specific info fingerprinting

## `excludePixelRatio`
Skip device pixel ratio

## `excludeHardwareConcurrency`
Skip hardware concurrency

## `excludeWebGLVendorAndRenderer`
Skip detection of the graphic driver via WebGL API

## `excludeDeviceMemory`
Skip device memory detection
