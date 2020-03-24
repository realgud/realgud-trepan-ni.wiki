When you run `M-x realgud-trepan-ni` a [*command buffer*](https://github.com/realgud/realgud/wiki/How-to-Use#command-buffer) is needed.

Since nodejs' "require" function can depend on the current working directory getting set properly, it may be important to note how the current working directory is set.

First, let's remove `realgud-trepan-ni` from the equation. When you run `trepan-ni` the directory where you ran `trepan-ni` becomes the current working directory: 

```console
$ cd /tmp
$ trepan-ni /tmp/testing/gcd.js
< Debugger listening on ws://127.0.0.1:9229/e2c86dd9-9baf-4bb7-9029-a6d491ea6e8a
< For help see https://nodejs.org/en/docs/inspector
connecting to 127.0.0.1:9229 ... ok
(trepan-ni) < Debugger attached.
(trepan-ni) Break on start in testing/gcd.js:1
 -> 1 (function (exports, require, module, __filename, __dirname) { //!/usr/bin/env node
    2 var util = require("util");
    3 require("console");
(trepan-ni) process.cwd()
'/tmp'
(trepan-ni) quit
trepan-ni: That's all, folks!
$ cd testing 
$ trepan-ni /tmp/testing/gcd.js
< Debugger listening on ws://127.0.0.1:9229/5b7624ab-48c8-4258-9f78-0c4b21826e0a
< For help see https://nodejs.org/en/docs/inspector
connecting to 127.0.0.1:9229 ... ok
(trepan-ni) < Debugger attached.
(trepan-ni) Break on start in gcd.js:1
 -> 1 (function (exports, require, module, __filename, __dirname) { //!/usr/bin/env node
    2 var util = require("util");
    3 require("console");
(trepan-ni) process.cwd()
'/tmp/testing'
(trepan-ni) quit
$ 
```


Ok. Now with that let's add back in *realgud*. The thing here is that the code isn't doing anything special, it is using GNU Emacs' default behavior when creating or reusing process buffers. 

So that means that whatever directory was the current directory when you issued say `M-x realgud-trepan-ni` will be the current directory of the process buffer. And so there is no confusion (and to make it easier to report this kind of stuff when you create issues) it is printed at the top of the buffer. 
