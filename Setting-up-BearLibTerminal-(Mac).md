In order to use Gogue, [BearLibTerminal](http://foo.wyrd.name/en:bearlibterminal) must be present and configured on your system. The choice to use BearLibTerminal (henceforth BLT) was made due to its wonderful set of functionality, and generally easy to use API.

1. Download BLT for Mac [here](http://foo.wyrd.name/en:bearlibterminal#download) - Make sure to get the Mac distribution. Un-archive it somewhere.

2. In your $GOPATH/src directory, create a new directory called `bearlibterminal`.

3. From your BLT download, copy the `OSX/libBearLibTerminal.dylib` file to `/usr/local/lib`

4. From your BLT download, copy the `BearLibTerminal.go` file from `Include/Go` into `$GOPATH/src/bearlibterminal`.

5. Also from the BLT download, copy `C/BearLibTerminal.h` file to your `$GOPATH/src/bearlibterminal` 

6. From a terminal, navigate to your `$GOPATH/src/bearlibterminal` directory, and run `go mod init`. This should create a `go.mod` file in your bearlibterminal directory, and with that, we are all set to use BearLibTerminal in our Gogue projects!

You can also run `go build` in your bearlibterminal project just to ensure everything is linked correctly. If theres no output from that command, you're good to go.
