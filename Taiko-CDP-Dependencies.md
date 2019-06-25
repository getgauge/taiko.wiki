## The page captures the CDP APIs used by Taiko for various purposes.

Firefox has proposed CDP support. The list is here: https://wiki.mozilla.org/Remote/PuppeteerCDPUsage

|API|Edge|Firefox(proposed)|Taiko API|
|---|:--:|  :--:  |---------|
|[Browser.grantPermissions](https://chromedevtools.github.io/devtools-protocol/tot/Browser#method-grantPermissions)|yes|Yes|overridePermissions|
|[Browser.resetPermissions](https://chromedevtools.github.io/devtools-protocol/tot/Browser#method-resetPermissions)|yes|Yes|clearPermissions|
|[DOM.getDocument](https://chromedevtools.github.io/devtools-protocol/tot/DOM#method-getDocument)|yes|No|connect|
|[DOM.requestNode](https://chromedevtools.github.io/devtools-protocol/tot/DOM#method-requestNode)|yes|No|connect|
|[DOM.setFileInputFiles](https://chromedevtools.github.io/devtools-protocol/tot/DOM#method-setFileInputFiles)|yes|yes|attach|
|[DOM.getBoxModel](https://chromedevtools.github.io/devtools-protocol/tot/DOM#method-getBoxModel)|yes|yes|_all actions for highlight_|
|[Emulation.setDeviceMetricsOverride](https://chromedevtools.github.io/devtools-protocol/tot/Emulation#method-setDeviceMetricsOverride)|yes|yes|setViewPort|
|[Emulation.setGeolocationOverride](https://chromedevtools.github.io/devtools-protocol/tot/Emulation#method-setGeolocationOverride)|yes|yes|setLocation|
|[Input.dispatchMouseEvent](https://chromedevtools.github.io/devtools-protocol/tot/Input#method-dispatchMouseEvent)|yes|yes|dragAndDrop, hover, click, mouseAction|
|[Input.dispatchKeyEvent](https://chromedevtools.github.io/devtools-protocol/tot/Input#method-dispatchKeyEvent)|yes|yes|write|
|[Input.dispatchTouchEvent](https://chromedevtools.github.io/devtools-protocol/tot/Input#method-dispatchTouchEvent)|yes|yes|tap|
|[Network.setUserAgentOverride](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-setUserAgentOverride)||yes|emulateDevice|
|[Network.setCookie](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-setCookie)|yes|yes|setCookie|
|[Network.clearBrowserCookies](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-canClearBrowserCookies)|yes|No|clearBrowserCookies, deleteCookies|
|[Network.deleteCookies](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-deleteCookies)|yes|yes|deleteCookies|
|[Network.getCookies](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-getCookies)|yes|yes|getCookies|
|[Network.setExtraHTTPHeaders](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-setExtraHTTPHeaders)|yes|yes|goto|
|[Network.requestWillBeSent](https://chromedevtools.github.io/devtools-protocol/tot/Network#event-requestWillBeSent)|yes|yes|connect|
|[Network.loadingFinished](https://chromedevtools.github.io/devtools-protocol/tot/Network#event-loadingFinished)|yes|yes|connect|
|[Network.loadingFailed](https://chromedevtools.github.io/devtools-protocol/tot/Network#event-loadingFailed)|yes|yes|connect|
|[Network.responseReceived](https://chromedevtools.github.io/devtools-protocol/tot/Network#event-responseReceived)|yes|yes|connect|
|[Network.setCacheDisabled](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-setCacheDisabled)|yes|yes|connect|
|[Network.setRequestInterception](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-setRequestInterception)|yes|yes|connect|
|[Network.continueInterceptedRequest](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-continueInterceptedRequest)|yes|yes|connect|
|[Network.emulateNetworkConditions](https://chromedevtools.github.io/devtools-protocol/tot/Network#method-emulateNetworkConditions)|yes|yes|emulateNetwork|
|[Overlay.highlightQuad](https://chromedevtools.github.io/devtools-protocol/tot/Overlay#method-highlightQuad)|yes|No|dragAndDrop|
|[Overlay.highlightRect](https://chromedevtools.github.io/devtools-protocol/tot/Overlay#method-highlightRect)|yes|No|mouseAction|
|[Overlay.hideHighlight](https://chromedevtools.github.io/devtools-protocol/tot/Overlay#method-hideHighlight)|yes|No|_all actions highlight_|
|[Page.reload](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-reload)|yes|yes|reload|
|[Page.getNavigationHistory](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-getNavigationHistory)|yes|yes|goForward, goBack|
|[Page.navigateToHistoryEntry](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-navigateToHistoryEntry)|yes|yes|goForward, goBack|
|[Page.captureScreenshot](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-captureScreenshot)|yes|yes|screenshot|
|[Page.getLayoutMetrics](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-getLayoutMetrics)|yes|yes|screenshot|
|[Page.handleJavascriptDialog](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-getLayoutMetrics)|yes|yes|accept, dismiss|
|[Page.bringToFront](https://chromedevtools.github.io/devtools-protocol/tot/Page/#method)-bringToFront|yes|yes|connect|
|[Page.domContentEventFired](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-domContentEventFired)|yes|yes|connect|
|[Page.frameScheduledNavigation](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-frameScheduledNavigation)|yes|No|event: frameNavigationEvent|
|[Page.frameClearedScheduledNavigation](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-frameClearedScheduledNavigation)|yes|No|Resolve: frameNavigationEvent|
|[Page.frameNavigated](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-frameNavigated)|yes|yes|Resolve: frameNavigationEvent|
|[Page.frameStartedLoading](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-frameStartedLoading)|yes|no|Event: frameEvent|
|[Page.frameStoppedLoading](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-frameStoppedLoading)|yes|no|Resolve: frameEvent|
|[Page.loadEventFired](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-loadEventFired)|yes|yes|Event: loadEventFired||setLifecycleEventsEnabled|https://chromedevtools.github.io/devtools-protocol/tot/Page#method-setLifecycleEventsEnabled|yes|yes|Lifecycle events|
|[Page.lifecycleEvent](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-lifecycleEvent)|yes|yes|Page lifecycle events|
|[Page.javascriptDialogOpening](https://chromedevtools.github.io/devtools-protocol/tot/Page#event-javascriptDialogOpening)|yes|yes|Dialog events - alert, confirm, prompt, onbeforeunload|
|[Page.navigate](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-navigate)|yes|yes|goto|
|[Security.setIgnoreCertificateErrors](https://chromedevtools.github.io/devtools-protocol/tot/Security#method-setIgnoreCertificateErrors)|yes|No|connect|
|[Target.createTarget](https://chromedevtools.github.io/devtools-protocol/tot/Target#method-createTarget)|yes|yes|openTab|
|[Target.setDiscoverTargets](https://chromedevtools.github.io/devtools-protocol/tot/Target#method-setDiscoverTargets)|yes|yes|connect|
|[Target.targetCreated](https://chromedevtools.github.io/devtools-protocol/tot/Target#event-targetCreated)|yes|No|connect|
|[Target.getTargetInfo](https://chromedevtools.github.io/devtools-protocol/tot/Target#method-getTargetInfo)|yes|No|connect|


