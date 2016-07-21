### Build from source

The recommended way to install LemonSync is in a [virtualenv](http://virtualenv.readthedocs.org/en/latest/) using [pip](http://pip.readthedocs.org/en/latest/).

You must have python `2.7.x` installed for `LemonSync` to function. If you have pip already installed on your system you can run the following command to install `LemonSync`:

```
$ [sudo] pip install lemonsync   
```

If you do not have pip installed, you can install it from source:  

```
$ git clone git://github.com/lemonstand/LemonSync.git
$ cd LemonSync
$ python setup.py install   
```

To upgrade your version of lemonsync:

```
$ [sudo] pip install lemonsync --upgrade
```

**There are some issues when compiling some of the needed dependencies with Xcode 5.1 on Mac OS 10.9.**
To fix this you can upgrade Xcode command line tools to the latest version and install LemonSync by passing some extra arguments.

```
$ [sudo] ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future pip install lemonsync
```

If installing from source, you can pass in the extra command line arguments in the same way.

```
$ git clone git://github.com/lemonstand/LemonSync.git
$ cd LemonSync
$ ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future python setup.py install   
```

For more information on this clang issue, please see this [stack overflow](http://stackoverflow.com/questions/22313407/clang-error-unknown-argument-mno-fused-madd-python-package-installation-fa#comment34219420_22322645) question, or this [watchdog](https://github.com/gorakhargosh/watchdog/issues/224) issue.

### Prebuilt executable

If you're having problems installing LemonSync using [the method above](#build-from-source): we also provide a prebuilt executable (OS X/macOS-only for now).

1. [Download](https://github.com/lemonstand/lemonsync/raw/lemonsync-binary/lemonsync) the `lemonsync` file (~6MB) to your Downloads folder
2. Copy the `lemonsync` file to the `/usr/local/bin/` folder. You can open the folder in the Finder app by clicking Go > Go to Folder and entering `/usr/local/bin/` in the dialog. Alternatively you can use the Terminal app to copy the file: `cp ~/Downloads/lemonsync /usr/local/bin/`
3. Make the `lemonsync` file executable by entering the following command in Terminal: `chmod a+x /usr/local/bin/lemonsync`
4. Verify that LemonSync was installed correctly by entering `lemonsync -h` in the Terminal app. You should see the installed version number, which at the time of writing was `LemonSync v0.1.21-binary`