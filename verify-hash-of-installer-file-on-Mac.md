Create a new directory for each build of an installer you download, based on platform, Mac in this example:

Example:
/Users/chris/Downloads/RRO
/Users/chris/Downloads/RRO/Mac/build-27
/Users/chris/Downloads/RRO/Mac/build-27/RRO-8.0.1-Beta-OSX.pkg

1. Open up a terminal window
type in `shasum` and then press the space bar.

2. Open up Finder to the correct RRO build number directory.
With your mouse, drag the RRO installer .pkg file into the terminal window where you have just typed `shasum`. The terminal will auto complete the full path to the file, so you are sure to run a hash on the file you really want.