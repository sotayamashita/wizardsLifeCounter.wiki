:warning: It will be moved to [sotayamashita/knowledge](https://github.com/sotayamashita/knowledge) after the knowledge of it is accumulated. 

#### Contents

- [Features](#features)
- [Tips](#tips)
- [FGQ](#frequently-google-questions)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Features

### Update with Code Push

```bash
$ sudo npm install -g code-push-cli

$ code-push register
A browser is being launched to authenticate your account. Follow the instructions it displays to complete your registration.
Enter your access key:  xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

Successfully logged-in. Your session file was written to /path/to/.code-push.config. You can run the code-push logout command at any time to delete this file and terminate your session.

$ code-push app add wizardsLifeCounter
Successfully added the "wizardsLifeCounter" app, along with the following default deployments:
┌────────────┬───────────────────────────────────────┐
│ Name       │ Deployment Key                        │
├────────────┼───────────────────────────────────────┤
│ Production │ xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx │
├────────────┼───────────────────────────────────────┤
│ Staging    │ xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx │
└────────────┴───────────────────────────────────────┘
```

```javascript
import CodePush from "react-native-code-push";

class WizardsLifeCounter extends Component {
    componentDidMount() {
          CodePush.sync({installMode: CodePush.InstallMode.ON_NEXT_RESUME});
    }
}
```

- [Microsoft/react-native-code-push](https://github.com/Microsoft/react-native-code-push)

### Push notification

- [OneSignal](https://medium.com/differential/react-native-push-notifications-with-onesignal-9db6a7d75e1e#.sry8bp9un)
- [Firebase](https://medium.com/@tewolfe2/push-notifications-with-react-native-ios-and-firebase-cloud-messaging-fcm-6492b7326b53#.awzkmyr4g)

## Tips

### Development with JetBrains

Jetbrain provides powerful editors and supports React Native. If you have editors, there is no reason not to use them in your development. I have collected great link to boost your development.

**Enable Flow**

`Preferences > Languages & Frameworks > JavaScript > JavaScript Language version`. You should choose flow.

- [Using the Flow Type Checker](https://www.jetbrains.com/help/webstorm/2016.3/using-the-flow-type-checker.html)
- [Using External tools: ESLint autofix and React Native](https://blog.jetbrains.com/webstorm/2016/08/using-external-tools/)
- [Flow, better TypeScript support, debugging React Native apps, Stylelint, and more](https://blog.jetbrains.com/webstorm/2016/11/webstorm-2016-3/)
- [WebStorm 2016.3 EAP, 163.6512: React Native](https://blog.jetbrains.com/webstorm/2016/10/webstorm-2016-3-eap-163-6512/)

## Frequently Google Questions

### How to upgrade react native self ?

```
react-native upgrade
```

### How to run on device for debug

### How to run on device for production
**iOS**

1. Open Keychain and `Certificate Assistant` > `Request a Certificate From a Cerificate Authority ...`
1. ( Developer) - Certificates: Add iOS "Certificate"
1. ( Developer) - Identifiers: Registering an App ID and choose `Explicit App ID`
1. ( Developer) - Provisioning Profiles: `Add iOS Provisioning Profiles` > `Distribution` > `App Store`

## Troubleshooting

### ERROR  watch null EMFILE
```
ERROR  watch null EMFILE
{"code":"EMFILE","errno":"EMFILE","syscall":"watch null","filename":null}
Error: watch null EMFILE
    at exports._errnoException (util.js:860:11)
    at FSEvent.FSWatcher._handle.onchange (fs.js:1296:21)

See http://facebook.github.io/react-native/docs/troubleshooting.html
for common problems and solutions.
~
Process terminated. Press <enter> to close the window
```

https://github.com/facebook/react-native/issues/9309


### PCH was compiled with module cache path 

```
PCH was compiled with module cache path '/Users/me/place1/ios/build/ModuleCache/3R9LOJFOBFZVJ', but the path is currently
  '/Users/me/place2/app/ios/build/ModuleCache/3R9LOJFOBFZVJ'
```

```
rm -rf /path/to/ios/build
react-native run-ios
```

## References

- [Awesome React Native](https://github.com/jondot/awesome-react-native)
- [mxstbr/react-boilerplate](https://github.com/mxstbr/react-boilerplate)
- [Maintaining Your Signing Identities and Certificates](https://developer.apple.com/library/content/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html)