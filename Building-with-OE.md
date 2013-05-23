Some tricky details about how we build qtbase in OE

# mkspecs platform linux-oe-g++
Used to read most setting dynamically from shell environment

qmake5_base.bbclass exports variables like
* export OE_QMAKE_COMPILER = "${CC}"
* export OE_QMAKE_CC = "${CC}"
* export OE_QMAKE_CFLAGS = "${CFLAGS}"
* export OE_QMAKE_CXX = "${CXX}"
* export OE_QMAKE_CXXFLAGS = "${CXXFLAGS}"
* export OE_QMAKE_LINK = "${CXX}"
* export OE_QMAKE_LDFLAGS = "${LDFLAGS}"
* export OE_QMAKE_AR = "${AR}"
* export OE_QMAKE_STRIP = "echo"
* export QT_CONF_PATH = "${WORKDIR}/qt.conf"

And linux-oe-g++ is using them when building component, this needs to be expanded only when building component, not when building qtbase, because if some component is setting e.g. ARM_INSTRUCTION_SET = "arm", then it needs to be respected in this component and only in this component (not inherited from *FLAGS used when building qtbase).

# -external-hostbindir parameter
Cross-compilation as supported in upstream means, that host tools (qmake, uic, moc, ...) are built with platform set by -platform and then they are used for target build -xplatform. In OE we want to build host tools by separate qtbase-native recipe and then skip building tools in target recipe. This parameter says where to find host tools and also skips creating qt_tool_$${MODULE}.pri files which are normally used to add paths to tools just after they are built (we want to use tools from qtbase-native even after building tools for target).

# qt.conf override
to support parallel installation of qt4x11 and qt4e we're generating qt.conf file which sets different paths for those 2 variants, problem is that newer qmake supports sysroot and updating paths based on sysroot value doesn't seem to work well with our paths explicitly set in qt.conf

# /raw, /get variables
I haven't found it mentioned in any documentation, so I'll describe it here (for myself if I forget later)
qmake properties are defined in qmake/property.cpp
Each property has also property/get and property/raw variant (raw can be disabled by 3rd parameter in propList array set to true, only QT_INSTALL_* have it enabled)

* property/get is QLibraryInfo::rawLocation(propList[i].loc, QLibraryInfo::EffectivePaths);
* property/raw is QLibraryInfo::rawLocation(propList[i].loc, QLibraryInfo::FinalPaths);
* property is the same as property/raw for properties with /raw disabled
* property is QLibraryInfo::location(propList[i].loc); with /raw enabled

rawLocation is supported only when QT_BOOTSTRAPPED is defined, otherwise it works like QLibraryInfo::location()

    // Logic for choosing the right data source: if EffectivePaths are requested
    // and qt.conf with that section is present, use it, otherwise fall back to
    // FinalPaths. For FinalPaths, use qt.conf if present and contains not only
    // [EffectivePaths], otherwise fall back to builtins.

Be aware that configure generates qt.conf in ${B}/bin and qmake is looking for qt.conf in path relative to location of qmake, so it's different to call /OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/qmake (OE_QMAKE_QMAKE variable) and creating symlink "ln -sf ${OE_QMAKE_QMAKE} ${B}/bin/qmake" and running ${B}/bin/qmake.

here is example:
     $ cat bin/qt.conf 
     [EffectivePaths]
     Prefix=..

     [Paths]
     ExternalHostBinaries=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5
     Sysroot=/OE/oe-core/tmp-eglibc/sysroots/qemuarm

     $ bin/qmake -query | grep QT_INSTALL_BINS
     QT_INSTALL_BINS:/OE/oe-core/tmp-eglibc/sysroots/qemuarm/OE/oe-core/tmp-eglibc/work/armv5te-oe-linux-gnueabi/qtbase/5.0.0-r0.0/build/bin/bin
     QT_INSTALL_BINS/raw:/OE/oe-core/tmp-eglibc/work/armv5te-oe-linux-gnueabi/qtbase/5.0.0-r0.0/build/bin/bin
     QT_INSTALL_BINS/get:/OE/oe-core/tmp-eglibc/work/armv5te-oe-linux-gnueabi/qtbase/5.0.0-r0.0/build/bin

     $ /OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/qmake -query | grep QT_INSTALL_BINS
     QT_INSTALL_BINS:/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/bin

     $ cp bin/qt.conf /OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/
     OE @ ~/oe-core/tmp-eglibc/work/armv5te-oe-linux-gnueabi/qtbase/5.0.0-r0.0/build $ /OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/qmake -query | grep QT_INSTALL_BINS
     QT_INSTALL_BINS:/OE/oe-core/tmp-eglibc/sysroots/qemuarm/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/bin
     QT_INSTALL_BINS/raw:/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5/bin
     QT_INSTALL_BINS/get:/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/bin

It gets a bit more complicated because we patch qmake to respect QT_CONF_PATH variable when looking for qt.conf. Which sounds good (we don't need to care where qmake is, but in qtbase there is relative prefix '..' in EffectivePaths and that is applied to qmake location).

# Paths
There are 4 names of each, I'll write them in this order
* qmake variable + default value
* configure parameter
* qt.conf variable
* OE variable

It's not clear what should go where and mapping between variable names used in OE and qmake is not so simple 

	QT_INSTALL_PREFIX="$outpath"                              -prefix          Prefix             ${prefix}  
	QT_INSTALL_HEADERS="$QT_INSTALL_PREFIX/include"           -headerdir       Headers            ${includedir}/${QT_DIR_NAME}
	QT_INSTALL_LIBS="$QT_INSTALL_PREFIX/lib"                  -libdir          Libraries          ${libdir}
	QT_INSTALL_ARCHDATA="$QT_INSTALL_PREFIX"                  -archdatadir     ArchData           ${libdir}/${QT_DIR_NAME}
	QT_INSTALL_DATA="$QT_INSTALL_PREFIX"                      -datadir         Data               ${datadir}/${QT_DIR_NAME}
	QT_INSTALL_BINS="$QT_INSTALL_PREFIX/bin"                  -bindir          Binaries           ${bindir}/${QT_DIR_NAME}
	QT_INSTALL_LIBEXECS="$QT_INSTALL_ARCHDATA/libexec"        -libexecdir      LibraryExecutables ${libdir}/${QT_DIR_NAME}/libexec
	QT_INSTALL_PLUGINS="$QT_INSTALL_ARCHDATA/plugins"         -plugindir       Plugins            ${libdir}/${QT_DIR_NAME}/plugins
	QT_INSTALL_IMPORTS="$QT_INSTALL_ARCHDATA/imports"         -importdir       Imports            ${libdir}/${QT_DIR_NAME}/imports
	QT_INSTALL_QML="$QT_INSTALL_ARCHDATA/qml"                 -qmldir          Qml2Imports        ${libdir}/${QT_DIR_NAME}/qml
	QT_INSTALL_TRANSLATIONS="$QT_INSTALL_DATA/translations"   -translationdir  Translations       ${datadir}/${QT_DIR_NAME}/translations
	QT_INSTALL_DOCS="$QT_INSTALL_DATA/doc"                    -docdir          Documentation      ${docdir}/${QT_DIR_NAME}
	QT_INSTALL_SETTINGS="$QT_INSTALL_PREFIX/etc/xdg"  -sysconfdir|settingsdir  Settings           ${sysconfdir}/${QT_DIR_NAME}
	QT_INSTALL_EXAMPLES="$QT_INSTALL_PREFIX/examples"         -examplesdir     Examples           ${datadir}/${QT_DIR_NAME}/examples
	QT_INSTALL_TESTS="$QT_INSTALL_PREFIX/tests"               -testsdir        Tests              ${datadir}/${QT_DIR_NAME}/tests
	QT_HOST_PREFIX="$QT_INSTALL_PREFIX"                       -hostprefix      HostPrefix         empty
	QT_HOST_BINS="$QT_HOST_PREFIX/bin"                        -hostbindir      HostBinaries       ${bindir}/${QT_DIR_NAME}
	QT_HOST_DATA="$QT_HOST_PREFIX" or "$QT_INSTALL_ARCHDATA"  -hostdatadir     HostData           ${libdir}/${QT_DIR_NAME}
	QT_EXTERNAL_HOST_BINS empty by default                -external-hostbindir ExternalHostBinaries  ${STAGING_BINDIR_NATIVE}/${QT_DIR_NAME}
	CFG_SYSROOT empty by default                              -sysroot         Sysroot            ${STAGING_DIR_TARGET}
	PLATFORM      QMAKE_SPEC                                  -platform        HostSpec           ${OE_QMAKESPEC} 
	XPLATFORM     QMAKE_XSPEC                                 -xplatform       TargetSpec         ${OE_XQMAKESPEC}

# Possible sstate issues
build/src/corelib/global/qconfig.cpp is generated with full paths

	$ strings build/bin/qmake  | grep sysroot
	qt_prfxpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr
	qt_docspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/share/doc/qt5
	qt_hdrspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/include/qt5
	qt_libspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib
	qt_lbexpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib/libexec
	qt_binspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5
	qt_plugpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib/plugins
	qt_impspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib/imports
	qt_qml2path=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib/qml
	qt_adatpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib
	qt_datapath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/share/qt5
	qt_trnspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/share/qt5/translations
	qt_xmplpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/examples
	qt_tstspath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/tests
	qt_ssrtpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux
	qt_hpfxpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr
	qt_hbinpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/bin/qt5
	qt_hdatpath=/OE/oe-core/tmp-eglibc/sysroots/x86_64-linux/usr/lib

we shouldn't ever use these values as long as we provide qt.conf which overrides them, but maybe it would be safer to patch configure to generate some invalid values and make qmake fail when it's used without qt.conf.

# Bad paths in .la and .pc files
mkspecs/features/qt_module.prf defines replacements for .la/.pc/.prl files
Unfortunately it also removes defined SYSROOT so we end up with -L/usr/lib and -I/usr/include in .pc and .la files. Assuming that .prl can handle SYSROOT correctly, I'll patch qt_module.prf to replace only SYSROOT with '=' in .la, and $$rplbase/include with "$includedir" + $$rplbase/lib with "$libdir" for .pc.

OK, so .prl are not "relocatable", qtdeclarative is showing couple of "is unsafe for cross-compilation" warnings, because we get -L/usr/lib from .prl files. We can replace $$rplbase there with $$SYSROOT and add 
SSTATE_SCAN_FILES += "*.pri *.prl" for sstate to make them correct when reused from sstate on different path.

# Bad include paths and build failing to find qt5 headers
It's because using qt5 prefix for components outside qt5 (which are using qmake for builds, but do not include qt5(-native).inc) a is opt-in instead of opt-out.

See
https://github.com/meta-qt5/meta-qt5/commit/d8314098bf945b4db15302d47eae1d6fc2df882c
and
https://github.com/meta-qt5/meta-qt5/commit/4c197c6223a1c878dfa8c0277a91021c68091a93

You can put this in your recipe:

OE_QMAKE_PATH_HEADERS = "${OE_QMAKE_PATH_QT_HEADERS}"

It would be nice to have better separation between install paths and 
paths for -I.
