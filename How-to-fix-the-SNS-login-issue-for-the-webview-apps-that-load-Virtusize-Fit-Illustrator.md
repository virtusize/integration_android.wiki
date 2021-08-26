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