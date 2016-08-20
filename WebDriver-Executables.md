The Conductor framework simplifies things a little bit (as well as potentially making this more confusing) by allowing cross-platform WebDriver executables to exist.

ChromeDriver
===
### Mac Installation
  1. Open your terminal, and `cd` to the root directory that is using Conductor
  2. Paste this into your Mac terminal, and execute:

  ```sh
  \curl -k https://gist.githubusercontent.com/ddavison/936d843ad17140021fad/raw/ff4029d8e3874dc4e3d635bc1904a77d65032ce7/Mac.sh | sh
```
  
### Linux Installation
  1. Open your terminal, and `cd` to the root directory that is using Conductor
  2. Paste this into your Linux terminal, and execute:

  ```sh
  # 32 bit
  \curl -k https://gist.githubusercontent.com/ddavison/936d843ad17140021fad/raw/ff4029d8e3874dc4e3d635bc1904a77d65032ce7/Linux32.sh | sh
  # 64 bit
  \curl -k https://gist.githubusercontent.com/ddavison/936d843ad17140021fad/raw/ff4029d8e3874dc4e3d635bc1904a77d65032ce7/Linux64.sh | sh
  ```

### Windows Installation
  *there is no script for windows yet*
  1. [Download](https://chromedriver.storage.googleapis.com/index.html) the latest `chromedriver_win32.zip`
  2. Unzip `chromedriver.exe` and put it in the project root.

SafariDriver
===

### Mac (Only)

Download the official [Safari Extension](http://selenium-release.storage.googleapis.com/2.48/SafariDriver.safariextz) and ensure you are able to see the Selenium logo by the address bar.
![enabled extension](http://i.imgur.com/EpgPLwc.png)

IEDriver
========

### Windows (Only)

Download IEDriverServer.exe ([x86](http://selenium-release.storage.googleapis.com/2.52/IEDriverServer_Win32_2.52.0.zip), [x64](http://selenium-release.storage.googleapis.com/2.52/IEDriverServer_x64_2.52.0.zip))

Unzip the executable within, and rename IEDriverServer to `iedriver` and place it into the project directory.