This article will describe the process of setting up a BBS node that supports the hosting of boards. Other users can interact with the provided boards via a web-interface thin client hosted by the node.

## Preparation Steps

First, we need to have access to the `bbsnode` and `bbscli` binaries. Installation instructions can be found in the following links:

* For `bbsnode`: https://github.com/skycoin/bbs/blob/master/README.md
* For `bbscli`: https://github.com/skycoin/bbs/blob/master/cmd/bbscli/README.md

## Running the Node

For this example, we want to run the node with the following configurations:

* Configuration and data files are to be stored under `$HOME/.skybbs`.
* RPC port (used for command-line interface) is to be set as `8996`.
* We will have the node connect to one messenger server, at address `messenger.skycoin.net:8080`.
* The web interface thin client will be served via port `8080`.
* The web interface static files will be served via `$GOPATH/github.com/skycoin/bbs/static/dist`.

Hence, the `bbsnode` will be exectuted with the following options:

```bash
$ bbsnode
```

***Work In Progress***

