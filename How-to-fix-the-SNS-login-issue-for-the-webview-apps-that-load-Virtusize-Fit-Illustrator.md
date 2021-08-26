# Method 1: Without SDK integration

Make sure your `WebView` doesn't set SupportMultipleWindows to true. Otherwise, it's recommended to integrate the SDK. 

#### 1. Add [VirtusizeFitIllustratorFragment.kt](https://github.com/virtusize/integration_android/blob/master/libsource/src/main/java/com/virtusize/libsource/ui/VirtusizeFitIllustratorFragment.kt)


#### 2. Implement the code below for your `Webview`
```Kotlin
val String.isFitIllustratorURL: Boolean
    get() = this.contains("virtusize") && this.contains("fit-illustrator") && !this.contains("#") && !this.contains("oauth")

var webView: WebView

webView.webViewClient = object : WebViewClient() {
    override fun shouldOverrideUrlLoading(view: WebView?, url: String): Boolean {
        url?.let {
            if (url.isFitIllustratorURL) {
                VirtusizeFitIllustratorFragment.launch(context, url)
                return true
            }
        }
        return super.shouldOverrideUrlLoading(view, url)
    }

    override fun shouldOverrideUrlLoading(
        view: WebView?,
        request: WebResourceRequest?
    ): Boolean {
        request?.let {
            if (request.isFitIllustratorURL) {
                VirtusizeFitIllustratorFragment.launch(context, request.url.toString())
                return true
            }
        }
        return super.shouldOverrideUrlLoading(view, request)
    }
}
```

# Method 2: With SDK integration
#### Solution 1: Replace `WebView` with **`VirtusizeFitIllustratorWebView`**
or
#### Solution 2: Use the original `WebView` and implement the code below **only if the `Webview` doesn't set SupportMultipleWindows to true**
```Kotlin
var webView: WebView

webView.webViewClient = object : WebViewClient() {
    override fun shouldOverrideUrlLoading(view: WebView?, url: String): Boolean {
        url?.let {
            if (url.isFitIllustratorURL) {
                VirtusizeFitIllustratorFragment.launch(context, url)
                return true
            }
        }
        return super.shouldOverrideUrlLoading(view, url)
    }

    override fun shouldOverrideUrlLoading(
        view: WebView?,
        request: WebResourceRequest?
    ): Boolean {
        request?.let {
            if (request.isFitIllustratorURL) {
                VirtusizeFitIllustratorFragment.launch(context, request.urlString)
                return true
            }
        }
        return super.shouldOverrideUrlLoading(view, request)
    }
}
```