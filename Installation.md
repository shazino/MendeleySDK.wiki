> Instead of adding the source files directly to your project, you may want to consider using CocoaPods to manage your dependencies. Follow the instructions on the CocoaPods site to install the gem, and specify MendeleySDK as a dependency in your Podfile with `pod 'MendeleySDK', '1.0'`.

## Download

Using Git, you can download MendeleySDK (dependencies included) with just one command line.

```
git clone --recursive git@github.com:shazino/MendeleySDK.git
```


## Configuration

1/ Create a new project with Xcode (with ARC enabled).

2/ Drag and drop the following files into your project navigator.

- MendeleySDK/MendeleySDK/*
- MendeleySDK/AFOAuth1Client/AFOAuth1Client/*
- MendeleySDK/AFOAuth1Client/AFNetworking/AFNetworking/*

3/ At this point, AFOAuth1Client and AFNetworking don’t use ARC, so you’ll need to set the `-fno-objc-arc` compiler flag for all their files (as explained [here](http://stackoverflow.com/questions/6646052/how-can-i-disable-arc-for-a-single-file-in-a-project)).

![Disable ARC for AFOAuth1Client and AFNetworking](https://github.com/shazino/MendeleySDK/wiki/images/Xcode-disable-ARC.png)

4/ Define your API consumer key and secret (in your AppDelegate.m, for instance):

```objective-c
NSString * const kMDLConsumerKey    = @"###my_consumer_key###";
NSString * const kMDLConsumerSecret = @"###my_consumer_secret###";
```

If you don’t have a consumer key and secret, go to the [Mendeley Developers Portal](http://dev.mendeley.com/applications/register/) and register your application first.

5/ The Mendeley Open API uses [3leg OAuth 1.0](http://apidocs.mendeley.com/home/authentication) authentication. In order to gain access to protected resources, your application will open Mobile Safari and prompt for user credentials. iOS will then switch back to your application using a custom URL scheme. It means that you need to set it up in your Xcode project.

- Open the project editor, select your main target, click the Info button.
- Add a URL Type, and type a unique URL scheme (for instance ’mymendeleyclient’).

![Xcode URL types](https://github.com/shazino/MendeleySDK/wiki/images/Xcode-URL-types.png)

- Update your app delegate to notify MendeleySDK as following:

```objective-c
#import "AFOAuth1Client.h"

NSString * const kMDLURLScheme = @"##INSERT-URL-SCHEME-HERE##";

(…)

- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation
{
    if ([[url scheme] isEqualToString:kMDLURLScheme])
    {
        NSNotification *notification = [NSNotification notificationWithName:kAFApplicationLaunchedWithURLNotification object:nil userInfo:[NSDictionary dictionaryWithObject:url forKey:kAFApplicationLaunchOptionsURLKey]];
        [[NSNotificationCenter defaultCenter] postNotification:notification];
    }
    
    return YES;
}
```
_Note: you can skip this step if you only use public resources_

Okay, you should be ready to go now! You can also take a look at the demo iOS app and see how things work.