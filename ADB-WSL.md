Steps to setup android device debugging environment on a WSL platform:
* Download [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools) for both Windows and Linux. Both must have the same adb version. Verify the adb version using the following command:
`
$ adb version
`
* ADB has two components, a client and a server. The server will be hosted on the Windows. The client will run inside WSL.
* Start the ADB server. This might trigger a Windows Firewall alert. Make sure you allow access.
`
$ adb.exe -a -P 5037 nodaemon server
`
* Obtain the IP address of the windows host. Then, move to WSL to start the ADB client.
`
$ adb -H <Windows Host IP Address> -P 5037 devices
`
* Alternatively, you can set the ADB_SERVER_SOCKET variable inside the WSL. With this, you wouldn't need to specify the ADB server address and port on ADB client usage.
`
$ export ADB_SERVER_SOCKET=tcp:$(cat /etc/resolv.conf | awk '/nameserver/ {print $2}'):5037
`

# Useful Commands
* Install Application:
`
$ adb install -r -d -g <APK>
`
* Uninstall Application:
`
$ adb shell pm uninstall -k --user 0 <Package Name like org.tensorflow.lite.benchmark>
`
* List Processes:
`
$ adb shell ps
`
* Stop Application:
`
$ adb shell am force-stop <Package Name like org.tensorflow.lite.benchmark>
`
