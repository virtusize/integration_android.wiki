Opening popup window links such as Facebook Login, Google Login, etc. doesn't work because the Android WebView blocks them by default

So the SNS buttons are turned off when Virtusize is loaded on a WebView and you need to handle it by using the native code. 

You can either integrate the SDK or implement the code on your own to enable and fix the SNS Login in Virtusize:

## Solution 1: SDK integration

### Step 1: Installation

#### Requirements

- minSdkVersion >= 21
- compileSdkVersion >= 30
- Setup in AppCompatActivity


#### Installation

In your root `build.gradle` file, add the following dependency:

```groovy
allprojects {
  repositories {
      maven { url 'https://jitpack.io' }
  }
}
```

In your app `build.gradle` file, add the following dependencies:

```groovy
dependencies {
  implementation 'com.github.virtusize:integration_android:2.3.1'
}
```


#### Proguard Rules

If you are using Proguard, add following rules to your proguard rules file:

```
-keep class com.virtusize.libsource.**
```

### Step 2: Replace your `WebView` with `VirtusizeWebView`

To let users to sign up or log in with the web version of Virtusize integration in your webview, please replace your `WebView` with **`VirtusizeWebView`** in your Kotlin or Java file and XML file to fix and enable SNS login in Virtusize.

- Kotlin/Java

  ```diff
  // Kotlin
  - var webView: WebView
  + var webView: VirtusizeWebView
  
  // Java
  - WebView webView;
  + VirtusizeWebView webView;
  ```

and

- XML

  ```diff
  - <WebView
  + <com.virtusize.libsource.VirtusizeWebView
      android:id="@+id/webView"
      android:layout_width="match_parent"
      android:layout_height="match_parent" />
  ```

## Solution 2: Code Implementation

### Step 1: Make sure your WebView enable the following settings:

```Kotlin
webView.settings.javaScriptEnabled = true
webView.settings.domStorageEnabled = true
webView.settings.databaseEnabled = true
webView.settings.supportMultipleWindows()
```

### Step 2: Implement the code below

```Kotlin
webView.webViewClient = object : WebViewClient() {
       override fun onPageFinished(view: WebView?, url: String?) {
           // Enable SNS buttons in Virtusize
           webView.evaluateJavascript("javascript:window.virtusizeSNSEnabled = true;", null)

           // ..... The rest of your code
       }
}

webView.webChromeClient = object : WebChromeClient() {
    override fun onCreateWindow(
        view: WebView,
        dialog: Boolean,
        userGesture: Boolean,
        resultMsg: Message
    ): Boolean {
        // Obtain the popup window link or link title
        val message = view.handler.obtainMessage()
        view.requestFocusNodeHref(message)
        val url = message.data.getString("url")
        val title = message.data.getString("title")
        if (resultMsg.obj != null && resultMsg.obj is WebView.WebViewTransport && isLinkFromVirtusize(url, title)) {
            val popupWebView = WebView(view.context)
            popupWebView.settings.javaScriptEnabled = true
            // For the 403 error with Google Sign-In
            popupWebView.settings.userAgentString = System.getProperty("http.agent")
            popupWebView.webViewClient = object : WebViewClient() {
                override fun shouldOverrideUrlLoading(view: WebView, url: String): Boolean {
                    if (isExternalLinkFromVirtusize(url)) {
                        val intent = Intent(Intent.ACTION_VIEW, Uri.parse(url))
                        try {
                            context.startActivity(intent)
                        } finally {
                            return true
                        }
                    }
                    return false
                }
            }
            popupWebView.webChromeClient = object : WebChromeClient() {
                override fun onCloseWindow(window: WebView) {
                    webView.removeAllViews()
                }
            }
            val transport = resultMsg.obj as WebView.WebViewTransport
            view.addView(popupWebView)
            transport.webView = popupWebView
            resultMsg.sendToTarget()
            return true
        }

        // ..... The rest of your code
    }
}

/**
 * Checks if the URL is a Virtusize external link to be opened with a browser app
 */
private fun isExternalLinkFromVirtusize(url: String?): Boolean {
    return (url?.contains("virtusize") == true && url.contains("privacy")) ||
            url?.contains("surveymonkey") == true
}

/**
 * Checks if the URL or the link title is from Virtusize
 */
private fun isLinkFromVirtusize(url: String?, title: String?): Boolean {
    return isExternalLinkFromVirtusize(url) ||
            /* Facebook Auth link title */ title?.contains("Facebook") == true ||
            /* Google Auth link title */ title?.contains("Google") == true
}
```