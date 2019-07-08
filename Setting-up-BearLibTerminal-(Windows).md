In order to use Gogue, [BearLibTerminal](http://foo.wyrd.name/en:bearlibterminal) must be present and configured on your system. The choice to use BearLibTerminal (henceforth BLT) was made due to its wonderful set of functionality, and generally easy to use API.

1. Download BLT for Windows [here](http://foo.wyrd.name/en:bearlibterminal#download) - Make sure to get the Windows distribution. Un-archive it somewhere.

2. In your $GOPATH/src directory, create a new directory called `bearlibterminal`.

3. From your BLT download, copy the `BearLibTerminal.dll` and `BearLibTerminal.lib` files from the `Windows64` directory into your `$GOPATH/src/bearlibterminal` directory.

4. From your BLT download, copy the `BearLibTerminal.go` file from `Include/Go` into `$GOPATH/src/bearlibterminal`.

5. From a terminal, navigate to your `$GOPATH/src/bearlibterminal` directory, and run `go mod init`. This should create a `go,mod` file in your bearlibterminal directory, and with that, we are all set to use BearLibTerminal in our Gogue projects!