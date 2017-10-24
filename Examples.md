[Example 1: Upload file]
```
var PromiseSftp = require('promise-sftp');
var fs = require('fs');
var sftp = new PromiseSftp();

sftp.connect({host: 'hostname', user: 'username', password: 'pass'})
.then(function (serverMessage) {
  console.log("serverMessage:", serverMessage);
  return sftp.put('foo.txt', 'foo.remote-copy.txt');
}).then(function () {
  return sftp.end();
});
```
[Example 2]