Procedure to apply qtbase 5.1.1 patch
-------------------------------------
1. Get the opensource qtbase 5.1.1 component from web using the following command:
 wget http://download.qt.io/official_releases/qt/5.1/5.1.1/submodules/qtbase-opensource-src-5.1.1.tar.gz

2.Copy the tar file in the in the respective folder and extract it with the following command:
sudo tar -xvzf qtbase-opensource-src-5.1.1.tar.gz

3. Copy the patch file to "qtbase-opensource-src-5.1.1" folder and apply the patch with following commands
cd qtbase-opensource-src-5.1.1
patch -p1 < 0001-RDKCMF-963-generate-qtbase-patch-from-vanilla-OSS-qt.patch

Note:- There is another option "-p0" which can be also used for patch. For this option, the location of patch shall be one level up (opensource/src)
and the destination folder name shall be as specified in the patch file.
