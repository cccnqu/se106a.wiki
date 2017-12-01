# 發佈 App 到各家平台

## Node.js 套件發行 -- npm publish

```
$ npm version patch
$ git add -A
$ git commit -m "..."
$ git push origin master
$ npm publish
```

## electron.js 製作安裝版

參考完整範例： https://github.com/cccnqu/wp106a/tree/master/example/97-electron-builder-mt

```
$ npm run dist // 相當於執行 electron-builder 打包
```