> If you want to know this roadmap, please see [Trello](https://trello.com/b/MX4lBfXs/wizardslifecounter) :dog2:

#### Contents
- [What's included](#whats-included)
- [Tips](#tips)
- [Troubleshooting](#Troubleshooting)
- [References](#references)

## CI
- Travis CI
- Snyk

## What's included
- [React](https://github.com/facebook/react) ([BSD License](https://github.com/facebook/react/blob/master/LICENSE))
- [Redux](https://github.com/reactjs/redux) ([MIT](https://github.com/reactjs/redux/blob/master/LICENSE.md))
- [React Native](https://github.com/facebook/react-native) ([BSD License](https://github.com/google/material-design-icons/blob/master/LICENSE))
- [ESLint](https://github.com/eslint/eslint) ([?](https://github.com/eslint/eslint/blob/master/LICENSE))
- [Flowtype](https://github.com/facebook/flow) ([BSD License](https://github.com/facebook/flow/blob/master/LICENSE))
- [Styled Components](https://github.com/styled-components/styled-components) ([MIT](https://github.com/styled-components/styled-components/blob/master/LICENSE))
- [Material design Icons](https://github.com/google/material-design-icons/) ([Apache License](https://github.com/google/material-design-icons/blob/master/LICENSE))


## Tips
### Development with JetBrains
Jetbrain provides powerful editors and supports React Native. If you have editors, there is no reason not to use them in your development. I have collected great link to boost your development.

**Enable Flow**
`Preferences > Languages & Frameworks > JavaScript > JavaScript Language version`. You should choose flow:

- [Using the Flow Type Checker](https://www.jetbrains.com/help/webstorm/2016.3/using-the-flow-type-checker.html)
- [Using External tools: ESLint autofix and React Native](https://blog.jetbrains.com/webstorm/2016/08/using-external-tools/)
- [Flow, better TypeScript support, debugging React Native apps, Stylelint, and more](https://blog.jetbrains.com/webstorm/2016/11/webstorm-2016-3/)
- [WebStorm 2016.3 EAP, 163.6512: React Native](https://blog.jetbrains.com/webstorm/2016/10/webstorm-2016-3-eap-163-6512/)


## Troubleshooting
**ERROR  watch null EMFILE**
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
See https://github.com/facebook/react-native/issues/9309

**PCH was compiled with module cache path**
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
- [fb8](https://github.com/fbsamples/f8app)