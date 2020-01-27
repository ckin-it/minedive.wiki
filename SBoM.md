# Software bill of material

minedive project is composed by three main software components:

* [minedive](https://github.com/ckin-it/minedive) itself, a browser extensions (currently running on firefox and chrome);
* [godive](https://github.com/ckin-it/godive), the minedive rendez-vous server reference implementation (written in go);
* [minego](https://github.com/ckin-it/minego), a minedive headless node we will leverage on in order to develop a companion crawler;

## Dependencies

### minedive dependencies

* WebRTC browser own implementations
* https://github.com/dchest/tweetnacl-js
* https://github.com/dchest/tweetnacl-util-js

### godive dependencies

godive is written in go and compiled with go 1.13. Beside go "standard" library we use:

* https://golang.org/x/net/websocket
* https://golang.org/x/crypto/nacl/secretbox"

### minego dependencies 

minego is written in go and compiled with go 1.13. Beside go "standard" library we use:

* https://golang.org/x/net/websocket
* https://golang.org/x/crypto/nacl/secretbox"


