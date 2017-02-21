The [unlock configuration generator](https://appgratis.github.io/#/generator) is where you will configure your offers for the Unlock SDK.

Once you open it, you'll be presented with your offer list. If this is your first time using the website, it will be empty.
Any changes you make to that list will be remembered even if you close the tab.

![Offer creation page](https://github.com/AppGratis/website/blob/master/documentation_images/creating_the_offers/list.png?raw=true)

Press "New Offer" to begin. You'll be taken to a form allowing you to create your unlock offer.  

Here's a short description of the fields to begin with:  

### Offer description

|Name|Description|
|---|---|
|Token|The internal offer token. You'll never need to use this token directly, but it's what the SDK will use to know if an offer has already been redeemed.|
|Name|Offer name. Only for the offer generator, will not be available in the SDK.|
|Unlock Message|Message to display upon offer unlock. _Requires that this feature is implemented in your SDK integration_ _Optional_|
|Custom Data|Custom data JSON object. Will be given back to you in the SDK: useful for attaching additional information that might be of use when redeeming the offer. _Optional_|

### Redeem condition
Base conditions  

|Name|Description|
|---|---|
|Start Date|Offer start date/time _Required_|
|End Date|Offer end date/time _Optional_|
|New Users Only|Enable the offer only for users that installed your application on or after the offer's start date|
|Repeats|Repeat frequency. Useful for special offers such as "happy hour" or "crazy friday" _Optional_|

Repeating offer configuration
|Name|Description|
|---|---|
|Start Hour|Hour at which the offer will start. Use 0 for midnight. _Required_|
|End Hour|Hour at which the offer will end. Use 24 to make the offer last until midnight. _Required_|

### Resources

|Name|Description|
|---|---|
|Name|Resource name. This is what your SDK will use to redeem the right resource. _Required_|
|Quantity|Resource quantity to unlock. _Required_|

### Features

|Name|Description|
|---|---|
|Name|Resource name. This is what your SDK will use to redeem the right feature. _Required_|
|Time to live|Time that the feature should remain unlocked. Tick the box to specify one in minutes, otherwise the feature will be unlocked forever. _Required_| 


___  

Once you're done, you can head into the "Export" tab and integrate the resulting JSON into the native SDKs once they're setup.  

Next: How to use the unlock SDK ([iOS](https://github.com/AppGratis/unlock-ios/wiki/Using-the-iOS-SDK) | [Android](https://github.com/AppGratis/unlock-android/wiki/Using-the-Android-SDK))