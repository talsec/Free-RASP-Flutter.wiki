This page provides you all necessary information about [freeRASP integration](https://app.flutterflow.io/marketplace/item/hzraZYKu5ozPHaa06nDH) for [FlutterFlow](https://flutterflow.io/). Please read it carefully. If you have question, don't hesitate to [open an issue](https://github.com/talsec/Free-RASP-Flutter/issues/new/choose).

# Integration video
Check out the [integration video (6 minutes)](https://www.youtube.com/watch?v=39y5We3RDoA), but keep in mind that you might need to take a look at this page for some parts of the process.

[![freeRASP for FlutterFlow integration video](https://img.youtube.com/vi/39y5We3RDoA/0.jpg)](https://www.youtube.com/watch?v=39y5We3RDoA)

## Quick tips:
* freeRASP works with Android and iOS. No web, no desktop. Don't worry, you don't need to adjust anything in your FlutterFlow project.
* Integrate freeRASP **at the end** of your development cycle, as you'll need to [manually set minSdkVersion](https://github.com/talsec/Free-RASP-Flutter/wiki/FlutterFlow-Integration/_edit#android-minimal-sdk-level) to 23 (Android 6.0), which can't be done in FlutterFlow currently. You will need to export your code from FlutterFlow just for this adjustment.
* You will need to add a **disclosure screen** and submit **privacy policy statement**, check the [Data Collection, Processing, and GDPR compliance](https://github.com/talsec/Free-RASP-Community/tree/master#data-collection-processing-and-gdpr-compliance) for more details

# Integrating freeRASP

In this section, you will implement the imported freeRASP Action.

1. On your app's initial page, navigate to the **UI Builder**.
2. On the right panel, click on **Actions**.
3. In the **Action Flow Editor** box, click **Open**.
4. In the newly opened window, click on **On Page Load** at the top.
5. Click **Add Action** (or **+** and then **Add Action**, if you already have an Action).
6. On the right panel, search for the **runRASP** Custom Action.
7. Select the **runRASP** Action.

> ℹ️ In the **Set Function Arguments** section, you will find the configuration related arguments and several "onX" arguments. More about reactions in **[Handling threats](#handling-threats)** section.

## Providing configuration ([1:03](https://www.youtube.com/watch?v=39y5We3RDoA&t=63s))

The freeRASP Action requires several arguments to be filled to function. Some data are related to specific platforms.

If you are developing the application exclusively for one platform, you can omit the configuration part related to the other platform. If you don't want to provide configuration to unrelated platform, provide an empty string:

1. Click orange variable icon next to Value label
2. Scroll down to **Constants**
3. Click **Constant** to expand dropdown menu
4. Select **Empty String**

## Configuration parameters ([1:11](https://www.youtube.com/watch?v=39y5We3RDoA&t=71s))

### watcherMail

`watcherMail` is an email address designated for receiving [security reports](#security-report). Ensure that the email address follows the strict `name@domain.com` format.

### isProd 

`isProd` is a boolean flag that determines whether the freeRASP integration is in dev or release version.

The Dev version of freeRASP is intended for usage during the development phase. It serves the purpose of segregating development and production data, as well as disabling certain checks that are not applicable during the development process. These checks include:

- Emulator usage (`onSimulator`)
- Debugging (`onDebug`)
- Signing (`onAppIntegrity`)
- Unofficial store (`onUnofficialStore`)

### [Android] packageName ([1:35](https://www.youtube.com/watch?v=39y5We3RDoA&t=95s))

`packageName` is a unique identifier for your Android application.

You can find `packageName` value for your application in FlutterFlow settings:

1. Navigate to **Settings and Integrations**.
2. Locate and select **App Details**.
3. In the textbox labeled **Package Name**, you will find the package name associated with your application.

> ❗️ Do **NOT** use solutions such as [package_info_plus](https://pub.dev/packages/package_info_plus) to provide value of package name! Package name has to be hardcoded.

### [Android] signingCertHash ([1:48](https://www.youtube.com/watch?v=39y5We3RDoA&t=108s))

`signingCertHash` is a hash of the certificate of the key which was used to sign the application.

⚠️ **Value of hash must be encoded in Base64 form.** ⚠️

More about signing hash and how to obtain it: [GitHub Wiki Page | Getting Signing Certificate Hash](https://github.com/talsec/Free-RASP-Community/wiki/Getting-your-signing-certificate-hash-of-app).

### [Android] supportedStore *(optional)*

`supportedStore` is a third-party app store to which your application is uploaded. By including this store, freeRASP considers it as trusted source.

To add a store, add the package name of the store to the `supportedStore` list.

> 💡 Google Play store and Huawei AppGallery are supported out of the box. You don't need to add them.

### [iOS] bundleId ([2:29](https://www.youtube.com/watch?v=39y5We3RDoA&t=149s))

`bundleId` is a unique identifier for your iOS application.

More about bundle ID and how to obtain one: [FlutterFlow Documentation | App Deployment](https://docs.flutterflow.io/settings-and-integrations/app-settings/mobile-deployment/app-store-deployment-with-codemagic#1.-create-a-bundle-identifier).
### [iOS] teamId

`teamId` is a unique identifier assigned to a development team enrolled in the Apple Developer Program.

You can find your `teamId` on the Apple Developer portal:

1. Go to the website: https://developer.apple.com/account.
2. Log in using the account that is used to sign and release your app.
3. Scroll down to the **Membership details** section.
4. Look for the line labeled "Team ID" - the value of your teamId will be displayed there.

## Handling threats ([3:03](https://www.youtube.com/watch?v=39y5We3RDoA&t=183s))

The freeRASP Action offers multiple callbacks for handling threats. A callback is an [Action](https://docs.flutterflow.io/actions/actions) that gets triggered when a threat is detected.

To implement callback:

1. Open **Action Flow Editor** with runRASP action.
2. Open one of dropdown menus labeled "**onX**" on the right panel (X for given type of reaction, for example onAppIntegrity)
3. In the Action Flow Editor box, click on **Open**.
4. Implement your reaction.

Visit our [GitHub Wiki Page | Threat Detection](https://github.com/talsec/Free-RASP-Community/wiki/Threat-detection) to learn more details about the performed checks and their importance for app security.

# User Data Policies
See the generic information about freeRASP data collection [here](https://github.com/talsec/Free-RASP-Community/tree/master#data-collection-processing-and-gdpr-compliance).

Google Play [requires](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en) all app publishers to declare how they collect and handle user data for the apps they publish on Google Play. They should inform users properly of the data collected by the apps and how the data is shared and processed. Therefore, Google will reject the apps which do not comply with the policy.

Apple has a [similar approach](https://developer.apple.com/app-store/app-privacy-details/) and specifies the types of collected data. Check out [App Store User Data policy](https://github.com/talsec/Free-RASP-iOS/#step-4-app-store-user-data-policy) in the [iOS section](https://github.com/talsec/Free-RASP-iOS/) to ensure the compliance with App Store policies.

# Limitations

### Limited configuration

freeRASP for Flutter allows you to define multiple values for:

- Signing certificate hash
- Supported app store
- Bundle ID
  
Due to FlutterFlow's limitations, the current implementation of freeRASP for FlutterFlow only allows you to specify a single value for each of these attributes. If want to provide more values, you can download the code and adjust those parameters manually (see [freeRASP for Flutter | README.md](https://github.com/talsec/Free-RASP-Flutter#step-2-setup-the-configuration-for-your-app))

### Mobile support only

Currently, freeRASP supports only Android and iOS. When running the application in the FlutterFlow web client, freeRASP will not be initialized.

### [Android] Minimal SDK level

The minimum required Android SDK level for freeRASP is 23. FlutterFlow applications have a minimum SDK level of 21 by default.

This creates some restrictions:

- Deploying the application from the FlutterFlow web client is not possible.
- Downloading the APK from the FlutterFlow web client is not supported.

To overcome these limitations, we recommend following these steps:

1. Download the code.
2. Manually raise the SDK level in the `build.gradle` file to 23.
3. Deploy application using Google Play Console.

#### Raising SDK version ([4:08](https://www.youtube.com/watch?v=39y5We3RDoA&t=248s))

1. From root of your project, go to android > app > build.gradle
2. In defaultConfig update minSdkVersion to at least 23 (Android 6.0) or higher

```groovy
android {
...
defaultConfig {
    ...
    minSdkVersion 23
    ...
    }
...
}
```