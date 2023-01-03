* install [Visual Studio](https://visualstudio.microsoft.com) with c++ classical applications module  
![](https://ia.wampi.ru/2021/09/25/SNIMOK-EKRANA-2021-09-25-115853.png)
* install [Qt](https://www.qt.io/download-qt-installer)  
![](https://ic.wampi.ru/2021/09/25/SNIMOK-EKRANA-2021-09-24-141615.png)
![](https://im.wampi.ru/2023/01/03/68747470733a2f2f69612e77616d70692e72752f323032312f30392f32352f534e494d4f4b2d454b52414e412d323032312d30392d32342d3134313730302e706e67.png)  
  make sure use have `C:/Qt/5.15.2/mingw81_64` directory
* install nim
  * download [choosenim](https://github.com/dom96/choosenim/releases)
  * `choosenim stable`
  * add `%HOME%/.choosenim/toolchains/1.6.10/bin` to PATH
* install zlib if it is not installed
```sh
powershell -Command "(New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/horta/zlib.install/master/install.bat', 'install.bat')"; ./install.bat
```
* build and install [TagLib](https://github.com/taglib/taglib)
```sh
git clone https://github.com/taglib/taglib
cd taglib; md build; cd build
cmake -G "MinGW Makefiles" -DCMAKE_INSTALL_PREFIX=C:\Libraries\taglib -DBUILD_SHARED_LIBS=OFF -DENABLE_STATIC_RUNTIME=ON ..
make
make install
```
* clone [DMusic](https://github.com/levovix0/DMusic) and open cmd in this directory, build
```sh
nimble build
```
* copy `dmusic.exe` to new directory and open this directory in cmd
* deploy release build using windeployqt
```sh
C:/Qt/5.15.2/mingw81_64/bin/windeployqt.exe --qmldir DMUSIC_SOURCE_DIRECORY/qml ./dmusic.exe
```
* run DMusic