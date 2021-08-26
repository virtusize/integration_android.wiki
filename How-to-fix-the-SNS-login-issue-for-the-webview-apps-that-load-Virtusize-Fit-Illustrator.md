# The Reason of the Fix
The Android WebView blocks popup windows by default, so the SNS login popup window in a WebView has to be handled properly in the code.

# Step 1. SDK integration
## Requirements

- minSdkVersion >= 21
- compileSdkVersion >= 30
- Setup in AppCompatActivity

## Getting Started

If you'd like to continue using the old Version 1.x.x, refer to the branch [v1](https://github.com/virtusize/integration_android/tree/v1).


### 1. Installation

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

# Step 2

#### Solution 1: Replace your `WebView` that loads Virtusize Fit Illustrator with **`VirtusizeFitIllustratorWebView`**
or
#### Solution 2: Use the original `WebView` and implement the code below _only if the `Webview` doesn't set SupportMultipleWindows to true_
```Kotlin
var webView: WebView

webView.webViewClient = object : WebViewClient() {
    override fun shouldOverrideUrlLoading(view: WebView?, url: String?): Boolean {
        // Add the following code
        url?.let {
            if (url.isFitIllustratorURL) {
                VirtusizeFitIllustratorFragment.launch(/** Pass the activity context here **/, url)
                return true
            }
        }
        // Below this comment should be the rest of your code
        // ...
    }

    override fun shouldOverrideUrlLoading(
        view: WebView?,
        request: WebResourceRequest?
    ): Boolean {
        // Add the following code
        request?.let {
            if (request.isFitIllustratorURL) {
                VirtusizeFitIllustratorFragment.launch(/** Pass the activity context here **/, request.urlString)
                return true
            }
        }
        // Below this comment should be the rest of your code
        // ...
    }
}
```

#### Solution 3: Use the original `WebView` and implement the code below if the `Webview` sets SupportMultipleWindows to true
WIP