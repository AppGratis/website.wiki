AppGratis Unlock is a library for iOS and Android that help you manage promotions with a configurable offer list.

At the moment, AppGratis Unlock limitations are:
* No support for promo-codes as redeeming features and resources is automatic based on your offer rules.
* No restore function at the user-level or device-level as we do not provide any server-side logic.

Your app can offer 2 kinds of items:
* Features are one time, restorable items such as a new character, level, pro mode, etc.. They can have a value (string) to help you manage the unlock (e.g.: No ads, Level pack: EXTRA_LEVELS).
* Resources are consumable, non restorable items like currency, power-ups, lives, etc... They must have an amount (e.g.: Gold coins: 100, skips: 3).

All items have a reference, that your app will use to unlock the feature or resource once redeemed.

Let's get going! There are three steps to getting Unlock up and running:
* Creating your offers in the [Unlock configuration generator](https://appgratis.github.io/#/generator)
* Setting up the [iOS](https://github.com/AppGratis/unlock-ios) or [Android](https://github.com/AppGratis/unlock-android) SDK
* Loading the offer JSON into the SDK

[Next: Creating the offers](https://github.com/AppGratis/website/wiki/AppGratis-Unlock-:-Creating-the-offers)