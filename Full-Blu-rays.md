Blu-ray support is currently experimental, and is based on https://github.com/zoffline/BDInfoCLI-ng. Other BDInfo setups _should_ work, but feel free to open an issue if you encounter any problems.

# Ubuntu 20 setup
* Install requirements and build the program
```bash
sudo apt install mono-complete nuget
git clone https://github.com/zoffline/BDInfoCLI-ng
cd BDInfoCLI-ng
nuget restore -NonInteractive
xbuild /property:Configuration=Release /property:OutDir=/usr/src/app/build/
cp -r BDInfo/ ~/.config/ptpuploader/
```
* Set up config.yml
```diff
 tools:
   bdinfo:
-    path: # Needs to be set for Bluray support
+    path: mono ~/.config/ptpuploader/BDInfo/build/BDInfo.exe
```