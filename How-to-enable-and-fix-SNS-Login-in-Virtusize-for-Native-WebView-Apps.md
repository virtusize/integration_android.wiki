## The Cause
Opening popup window links such as Facebook Login, Google Login, etc. doesn't work because the Android WebView blocks them by default, so the SNS buttons are turned off when Virtusize is loaded on a WebView and you need to handle it by using the native Swift code. You can either integrate the SDK or implement the code on your own to enable and fix the SNS Login in Virtusize:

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