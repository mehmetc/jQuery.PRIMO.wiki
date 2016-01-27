# jQuery.PRIMO.js or jQuery.PRIMO.min.js
Make sure that the library gets loaded. Open your browser console and type:

```js
   jQuery.PRIMO.version
```

This should return a version number

```
   "1.0.0"
```

# jQuery.PRIMO.jar
This is the server component and it creates a restful endpoint see this [repository](https://github.com/mehmetc/jQuery.PRIMO.jar) for more info.

### requesting the version of the server component
```url
    http://yourlimo.installation/primo_library/libweb/jqp/version
```

```json
   {
    "build":"",
    "version":"1.0.0"
   }
```