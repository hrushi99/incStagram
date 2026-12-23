# Frequently Asked Questions

## What is stillframe?

stillframe is an open-source Android patch for Instagram that removes distracting features such as feed, Reels, Explore and ads while keeping useful features like DMs, stories, profiles, search and notifications.

## Is stillframe affiliated with Instagram or Meta?

No. stillframe is an unofficial community project and is not affiliated with Instagram or Meta.

## Does stillframe collect my password?

No. stillframe does not collect, store, proxy, or transmit your credentials.

Instagram login still happens through the Instagram app itself.

## Can I build it myself?

Yes. Users are encouraged to build the APK themselves using the documented patching process.

## Why does Android warn me before installing the APK?

stillframe is distributed outside the Google Play Store, so Android may show warnings before installation. This is expected for APKs installed manually.

Only install APKs from the official stillframe GitHub releases, or build the APK yourself.

## Classic APK or Clone APK?

The classic APK replaces the regular Instagram app because it keeps Instagram's original package ID.

The clone APK is designed to install alongside the regular Instagram app by using a different package ID.

Use the clone APK if you want to keep the official Instagram app installed at the same time.

## Are blocked contents still downloaded?

Instagram still sends its normal API requests. stillframe filters successful content
responses after reception so the selected lists stay hidden; this can use more data
than builds that cancelled those requests. The app does not generate fake views or
interactions.

## Does stillframe block Instagram's telemetry?

Yes, by default. *Settings → Privacy → Block telemetry* cancels the requests that
upload Instagram's usage analytics (event batches, experiment logs, the ad pixel of the
in-app browser). Sign-in, security checks, messages and content requests are not
touched, and read receipts and story views have their own ghost-mode options. The
switch is independent of the Ads block, is on after an update too, and can always be
turned off, even with the permanent lock on.

## Can my Instagram account be banned?

stillframe is unofficial and modifies the Instagram Android app. This may violate Instagram's terms of service. Use it at your own risk.

## How does the Unlock timer work?

On builds that include it, open **stillframe settings → Content → Unlock timer**. The timer is off by default. Enable it, choose which blocked surfaces it can reopen, and set an allowance. The allowance refills daily at midnight or weekly on Monday at midnight.

Start a session from the timer page. A draggable countdown shows the time left. Tap it to pause or resume. Pausing blocks those surfaces again and preserves the remaining time. Skip forfeits the remaining allowance until the next refill. Starting, pausing, resuming, skipping or running out of time clears the cache and restarts Instagram.

Under Permanent lock, you can narrow the timer by selecting fewer surfaces, reducing the allowance, switching from daily to weekly refill, or turning it off.

## Why not use a WebView wrapper?

stillframe patches the real Android Instagram app instead of wrapping the website in a WebView. This allows it to keep the native app experience while removing specific distracting features.

## Why not use an accessibility-service blocker?

Accessibility blockers usually react to the interface after it appears. stillframe aims to remove or block distracting parts more directly through patches.

## Does stillframe remove all distractions?

The goal is to remove the most addictive parts while keeping useful social features. Some features may change or break when Instagram updates its app.
