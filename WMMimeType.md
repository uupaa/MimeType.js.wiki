WMMimeType.js は、ファイルの拡張子に対応する MimeType を返すライブラリです。  

## サポートしている拡張子と MimeType の一覧

現在のところ、ブラウザ上で多用されることのない(マイナーな)拡張子はサポートしていません。

```js
var SUFFIXES = {
        "bin":  "application/octet-stream",
        "ttf":  "application/x-font-ttf",
        "otf":  "font/opentype",
        "woff": "application/font-woff",
        "pdf":  "application/pdf",
        "swf":  "application/x-shockwave-flash",
        "mp3":  "audio/mp3",
        "wav":  "audio/wav",
        "mid":  "audio/midi",
        "midi": "audio/midi",
        "m4a":  "audio/x-m4a",
        "mp4":  "video/mp4",
        "mpg":  "video/mpeg",
        "mpeg": "video/mpeg",
        "gif":  "image/gif",
        "png":  "image/png",
        "jpg":  "image/jpeg",
        "jpeg": "image/jpeg",
        "svg":  "image/svg+xml",
        "svgz": "image/svg+xml",
        "txt":  "text/plain",
        "css":  "text/css",
        "htm":  "text/html",
        "html": "text/html",
        "js":   "text/javascript",
        "json": "application/json"
    };
```

#API

- [WMMimeType.isText][isText] 拡張子がテキスト系のものなら true を返します
- [WMMimeType.isFont][isFont] 拡張子がフォント系のものなら true を返します
- [WMMimeType.isImage][isImage] 拡張子が画像系のものなら true を返します
- [WMMimeType.isAudio][isAudio] 拡張子が音声系のものなら true を返します
- [WMMimeType.isVideo][isVideo] 拡張子が映像系のものなら true を返します
- [WMMimeType.getType][getType] 拡張子から MimeType を返します

[isText]: #wnmimetypeistext
[isFont]: #wnmimetypeisfont
[isImage]: #wnmimetypeisimage
[isAudio]: #wnmimetypeisaudio
[isVideo]: #wnmimetypeisvideo
[getType]: #wnmimetypegettype

## WMMimeType.isText

WMMimeType.isText(ext:IgnoreCaseString):Boolean は ext に指定した拡張子が、テキスト系のものならば true を返します。

ext は大文字小文字と、先頭のドットを無視して比較します。  
拡張子が txt, css, htm(html), js なら true になります。

```js
// code
function isText(ext) { // @arg IgnoreCaseString - "ext" or ".ext"
                       // @ret Boolean
    return /^text/.test(getType(ext));
}
```

```js
WMMimeType.isText(".html") // true
```


## WMMimeType.isFont

WMMimeType.isFont(ext:IgnoreCaseString):Boolean は ext に指定した拡張子が、フォント系のものならば true を返します。

ext は大文字小文字と、先頭のドットを無視して比較します。  
拡張子が ttf, otf, woff なら true になります。

```js
// code
function isFont(ext) { // @arg IgnoreCaseString - "ext" or ".ext"
                       // @ret Boolean
    return /font/.test(getType(ext));
}
```

```js
WMMimeType.isFont(".otf") // true
```

## WMMimeType.isImage

WMMimeType.isImage(ext:IgnoreCaseString):Boolean は ext に指定した拡張子が、画像系のものならば true を返します。

ext は大文字小文字と、先頭のドットを無視して比較します。  
拡張子が gif, png, jpg, jpeg, svg, svgz なら true になります。

```js
// code
function isImage(ext) { // @arg IgnoreCaseString - "ext" or ".ext"
                        // @ret Boolean
    return /^image/.test(getType(ext));
}
```

```js
WMMimeType.isImage(".png") // true
```

## WMMimeType.isAudio

WMMimeType.isAudio(ext:IgnoreCaseString):Boolean は ext に指定した拡張子が、音声系のものならば true を返します。

ext は大文字小文字と、先頭のドットを無視して比較します。  
拡張子が mp3, wav, mid, midi, m4a なら true になります。

```js
// code
function isAudio(ext) { // @arg IgnoreCaseString - "ext" or ".ext"
                        // @ret Boolean
    return /^audio/.test(getType(ext));
}
```

```js
WMMimeType.isAudio(".m4a") // true
```


## WMMimeType.isVideo

WMMimeType.isVideo(ext:IgnoreCaseString):Boolean は ext に指定した拡張子が、映像系のものならば true を返します。

ext は大文字小文字と、先頭のドットを無視して比較します。  
拡張子が mp4, mpg, mpeg なら true になります。

```js
// code
function isVideo(ext) { // @arg IgnoreCaseString - "ext" or ".ext"
                        // @ret Boolean
    return /^video/.test(getType(ext));
}
```

```js
WMMimeType.isVideo(".mpg") // true
```

## WMMimeType.getType

WMMimeType.getType(ext:IgnoreCaseString):String は ext に対応する MimeType を返します。

ext は大文字小文字と、先頭のドットを無視します。  
サポートしていない拡張子を指定した場合は、"application/octet-stream" を返します。

```js
// code
function getType(ext) { // @arg IgnoreCaseStrign - file extension. "ext" or ".ext"
                        // @ret String - mime type
//{@dev
    $valid($type(ext, "String"), getType, "ext");
//}@dev

    ext = ext.replace(/^./, "").toLowerCase();
    return MIMETYPES[ext] || MIMETYPES["bin"];
}
```

```js
WMMimeType.getType("svg");   // "image/svg+xml"
WMMimeType.getType(".json"); // "application/json"
```