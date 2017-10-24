Adding universal links to your android app requires a 2 step process:
- Add configuration to your AndroidManifest file
- Add the configuration keys to your account on https://app.rover.io/settings/android


## Step 1
In your AndroidManifest add the following. Make sure to replace `your-subdomain` with the one you configured through the CMS.
```xml
<activity android:name="io.rover.ExperienceActivity">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW"/>
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE"/>
        <data android:scheme="https" android:host="your-subdomain.rover.io" />
    </intent-filter>
</activity>
```

## Step 2

A few things are required before adding them to the CMS:
- **package_name**: The package name declared in the app's manifest.
- **sha256_cert_fingerprints**: The SHA256 fingerprints of your app’s signing certificate. You can use the following command to generate the fingerprint via the Java keytool:

```
$ keytool -list -v -keystore my-release-key.keystore
```

Where `my-release-key` is the key used to sign your app. If you are debugging, Android Studio generates a debug key which can usually be found at `$HOME/.android/debug.keystore`.

An example output after running the keytool command. Copy the SHA256 code!
```
...

Certificate fingerprints:
	 MD5:  5B:00:4B:C8:2F:12:FC:79:2D:80:4B:63:41:9E:1C:13
	 SHA1: 8E:2B:EE:F6:F3:2F:28:79:39:73:3F:36:B7:26:56:49:32:50:41:59
	 SHA256: 65:3B:5B:4E:5F:9B:EE:25:A7:A7:5F:33:BA:A8:23:E0:DD:47:CE:DE:4B:69:C6:42:E8:41:CF:68:CB:7E:7D:02
	 Signature algorithm name: SHA256withRSA
	 Version: 3
...

```

Now head over to https://app.rover.io/settings/android and add the package name and the SHA256 code.



### Verifying

To verify everything is working go to https://app.rover.io/experiences/list/published, click an experience and then grab the url by clicking the link icon in the top right. Email or SMS the Android device you are using to test. Once you click the link you should be asked to either open your app or Chrome. Select your app and verify the experience displays correctly.