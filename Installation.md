Installation tutorial of libpointing

## Mac OS X

You can install libpointing easily using **Homebrew** package manager.

Simply run the following in the terminal:

    brew install libpointing

### Using libpointing

To compile a project using libpointing simply link the library and the include directory:

   -lpointing -L/usr/local/lib

In addition, you can find the latest release on [Github releases](https://github.com/INRIA/libpointing/releases). Download the latest version and run `make && make install`.

## Windows

Please find compiled `lib`s [here](https://github.com/INRIA/libpointing/releases).
To use libpointing you will need to link `hid.lib` (installed with Windows Driver Kit) and `setupapi.lib`.

Note, if you are using QtCreator, deselect **Shadow build** to avoid linking problems.

## Linux (Ubuntu)

* Add the line `deb http://libpointing.org/distrib debian/` to the `/etc/apt/sources.list`
* Run `apt-get update`
* Run `apt-get install libpointing`
* Once libpointing is installed, you can directly use it by adding **-lpointing** flag.

In addition, you can download and install the latest release on [Github releases](https://github.com/INRIA/libpointing/releases).

## Building from sources

The full (Qt) project with additional subprojects now is available on [github](https://github.com/INRIA/libpointing). The repo also includes example applications, bindings, etc and transfer functions built with Echomouse. The only transfer functions that are not included in the source files are Os X and Windows transfer functions. They are available in compiled versions of the library.

#### On Mac OS or Linux

Qmake is used as a building tool. Run `qmake` and `make` in the root directory to compile all.

#### On Windows

Compile `all.pro` or open `pointing/pointing.vcxproj` to build without qmake.

Note, if you are using QtCreator, deselect **Shadow build** to avoid linking problems.

## Install libpointing with npm

Visit this [page](Node.js).