## List of options:

1. swfContainerId - specifies the dom element ID to be used for swf embedding
2. swfPath - specifies the path to the FontList.swf
3. userDefinedFonts - specifies an array of user-defined fonts to increase font fingerprint entropy
3. excludeUserAgent - user agent should not take part in FP calculation (https://developer.mozilla.org/en-US/docs/Web/API/NavigatorID/userAgent)
4. excludeLanguage - browser language (https://developer.mozilla.org/en-US/docs/Web/API/NavigatorLanguage/language)
5. excludeColorDepth - color depth (https://developer.mozilla.org/en-US/docs/Web/API/Screen/colorDepth)
6. excludeScreenResolution - screen resolution
1. excludeAvailableScreenResolution
7. excludeTimezoneOffset - user time zone
8. excludeSessionStorage - user browser support of session storage
9. excludeIndexedDB - user browser support of IndexedDB
10. excludeAddBehavior - IE specific 'AddBehavior' method detection
11. excludeOpenDatabase - user browser support of OpenDatabase
12. excludeCpuClass - detection of CPU class
13. excludePlatform - detection of OS platform
14. excludeDoNotTrack - is DoNotTrack set
15. excludeCanvas - skip canvas fingerprinting entirely (you will most likely not need to set this to true)
16. excludeWebGL - skip WebGL fingerprinting
17. excludeAdBlock - skip AdBlock detection
18. excludeHasLiedLanguages - skip check if user is trying to hide his browser language
19. excludeHasLiedResolution - skip check if user is trying to hide his screen resolution
20. excludeHasLiedOs - skip check if user is trying to hide his OS info
21. excludeHasLiedBrowser - skip check if user is trying to hide his browser information
22. excludeJsFonts - skip font detection with CSS "side channel"
23. excludeFlashFonts - skip font detection with Flash (disabled by default)
24. excludePlugins - skip plugin enumeration/detection
25. excludeIEPlugins - skip IE plugin enumeration/detection
26. excludeTouchSupport - skip touch screen specific info fingerprinting
27. excludePixelRatio - skip device pixel ratio
28. excludeHardwareConcurrency - skip hardware concurrency
29. excludeWebGLVendorAndRenderer - skip detection of the graphic driver via WebGL API
30. excludeDeviceMemory - skip device memory detection