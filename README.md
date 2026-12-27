
# Building MakeMKV on Ubuntu 26.10

Standard native build using Ubuntu's shared FFmpeg and OpenSSL libraries.

## 1. Install dependencies

```bash
sudo apt update
sudo apt install build-essential pkg-config libc6-dev \
    libssl-dev libexpat1-dev zlib1g-dev \
    libavcodec-dev libavutil-dev libgl1-mesa-dev qtbase5-dev
```

For a command-line-only build, omit `libgl1-mesa-dev` and `qtbase5-dev` and configure with `--disable-gui`.

## 2. Download MakeMKV

Download and extract both `makemkv-oss` and `makemkv-bin` from the [official Linux download page](https://forum.makemkv.com/forum/viewtopic.php?f=3&t=224).

At the time of writing, version 2.1.0 is available for the proprietary backend and version 2.1.1 for the open-source components.

## 3. Build and install the OSS package

```bash
cd makemkv-oss-2.1.1
./configure
make -j$(nproc)
sudo make install
cd ..
```

## 4. Install the proprietary backend

```bash
cd makemkv-bin-2.1.0
make
sudo make install
sudo ldconfig
```

Accept the licence agreement when prompted. Adjust the directory names to match the downloaded releases.

## 5. Test the installation

```bash
ldd "$(command -v makemkvcon)"
makemkvcon -r info disc:0
makemkv
```

**Note:** Check for existing APT/PPA installations (`dpkg -l | grep -i makemkv`) before installing to avoid overwriting package-managed files.

## 6. VLC and Kodi integration

Blu-ray playback without Java menus works flawlessly. Interactive Blu-ray Java (BD-J) menus are also well supported after setting the `JAVA_HOME` environment variable.

See [Kodi issue #30148](https://github.com/xbmc/xbmc/issues/30148) for a related discussion.

### 6.1. Locate the Java installation

First, identify the installed Java versions:

```bash
update-alternatives --config java
```

Example output:

```text
There are 4 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                         Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-25-openjdk-amd64/bin/java   2511      auto mode
  1            /opt/java-jdk/jdk1.8.0_321/bin/java           1         manual mode
  2            /opt/java-jdk/jdk1.8.0_321/bin/javac          1         manual mode
* 3            /usr/lib/jvm/java-21-openjdk-amd64/bin/java   2111      manual mode
  4            /usr/lib/jvm/java-25-openjdk-amd64/bin/java   2511      manual mode

Press <enter> to keep the current choice[*], or type selection number:
```

In this example, selection 3 (OpenJDK 21) is active.

### 6.2. Set JAVA_HOME

Set the `JAVA_HOME` environment variable:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
```

**Note:** `JAVA_HOME` must point to the root directory of the Java installation, without the trailing `/bin/java`.

VLC and Kodi can now be launched from the same terminal:

```bash
vlc
```

or:

```bash
kodi
```

For persistent configuration in interactive Bash sessions, add the export statement to `~/.bashrc`. Alternatively, configure `JAVA_HOME` directly in the respective `.desktop` launcher files.

### 6.3. Configure the Kodi desktop launcher

To prevent changes from being overwritten by package updates, create a local copy of the desktop launcher:

```bash
mkdir -p ~/.local/share/applications
cp /usr/share/applications/kodi.desktop \
    ~/.local/share/applications/
```

Edit the local `kodi.desktop` file and modify the `Exec` entry.

Example:

```ini
[Desktop Entry]
Version=1.0
Name=Kodi
GenericName=Media Center
GenericName[ru]=Медиацентр
GenericName[zh_CN]=媒体中心
Comment=Manage and view your media
Comment[ru]=Просмотр и управление мультимедиа
Comment[zh_CN]=管理和查看您的媒体
Exec=env JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 kodi
Icon=kodi
Terminal=false
Type=Application
Categories=AudioVideo;Video;Player;TV;
Actions=Fullscreen;Standalone;
```

Retain the remaining entries and desktop action sections of the original file. If the Fullscreen or Standalone desktop actions are used, modify their respective `Exec` entries accordingly.

### 6.4. Configure the VLC desktop launcher

The same approach can be used for VLC:

```bash
cp /usr/share/applications/vlc.desktop \
    ~/.local/share/applications/
```

For example, modify the `Exec` entry to:

```ini
Exec=env JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 vlc --started-from-file %U
```

Preserve any additional command-line arguments from the original desktop launcher.

**Note on library symlinks:** Creating the compatibility symlinks (`libaacs.so.0` and `libbdplus.so.0` pointing to `libmmbd.so.0`), as described in [this MakeMKV forum post](https://forum.makemkv.com/forum/viewtopic.php?t=22845), is no longer necessary for the tested configuration.

Modern versions of libbluray support MakeMKV's `libmmbd` library natively and include it in their search sequence for AACS and BD+ decryption. As long as `libmmbd.so.0` is installed in a standard library search path, libbluray can discover and load it directly.

If MakeMKV is to be explicitly preferred over the system's native AACS and BD+ libraries, the environment variables `LIBAACS_PATH` and `LIBBDPLUS_PATH` can be used:

```bash
export LIBAACS_PATH=libmmbd
export LIBBDPLUS_PATH=libmmbd
```

Note that the library name is specified without the `.so.0` suffix, as libbluray appends it internally.

This approach avoids modifying or replacing system libraries and preserves compatibility with package-managed installations.

### 6.5. Notes

- Setting `JAVA_HOME` explicitly allows the applications to use a specific Java installation independently of the system-wide default.
- Setting `JAVA_HOME` in `.bashrc` alone does not necessarily affect applications launched from the graphical desktop.
- Creating the library symlinks described in [this MakeMKV forum post](https://forum.makemkv.com/forum/viewtopic.php?t=22845) was not necessary for the tested configuration.
