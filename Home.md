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
- [React](https://github.com/facebook/react) 
- [Redux](https://github.com/reactjs/redux) 
- [React Native](https://github.com/facebook/react-native) 
- [ESLint](https://github.com/eslint/eslint)
- [Flowtype](https://github.com/facebook/flow) 
- [Styled Components](https://github.com/styled-components/styled-components)
- [Material design Icons](https://github.com/google/material-design-icons/)
- [Enzyme](http://airbnb.io/enzyme/)

## Writing Test
### Components Test with Enzyme

- [Using Enzyme to Test Components in React Native](https://github.com/airbnb/enzyme/blob/master/docs/guides/react-native.md)
- [Enzyme | Redux](http://redux.js.org/docs/recipes/WritingTests.html#components)

## Tips
### Development with JetBrains
Jetbrain provides powerful editors and supports React Native. If you have editors, there is no reason not to use them in your development. I have collected great link to boost your development.

**Enable Flow**
`Preferences > Languages & Frameworks > JavaScript > JavaScript Language version`. You should choose flow:

- [Using the Flow Type Checker](https://www.jetbrains.com/help/webstorm/2016.3/using-the-flow-type-checker.html)
- [Using External tools: ESLint autofix and React Native](https://blog.jetbrains.com/webstorm/2016/08/using-external-tools/)
- [Flow, better TypeScript support, debugging React Native apps, Stylelint, and more](https://blog.jetbrains.com/webstorm/2016/11/webstorm-2016-3/)
- [WebStorm 2016.3 EAP, 163.6512: React Native](https://blog.jetbrains.com/webstorm/2016/10/webstorm-2016-3-eap-163-6512/)


## Troubleshooting :warning:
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