## Development

### with Jetbrain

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