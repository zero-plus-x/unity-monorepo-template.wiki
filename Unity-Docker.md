## Docker Images

[https://gitlab.com/gableroux/unity3d](https://gitlab.com/gableroux/unity3d)

[https://hub.docker.com/r/gableroux/unity3d](https://hub.docker.com/r/gableroux/unity3d/)

### Docker Image name

```
gableroux/unity3d:<unity_version>[-component]
```

Examples:

- gableroux/unity3d:2020.1.0b5-linux-il2cpp
- gableroux/unity3d:2018.4.21f1-ios
- gableroux/unity3d:2020.1.0b5-android
- gableroux/unity3d:2020.1.0b5-webgl
- gableroux/unity3d:2019.3.9f1-mac
- gableroux/unity3d:2020.1.0b5-windows
- gableroux/unity3d:2019.3.9f1

## Manual License Activation

Unity supports manual offline activation

[https://docs.unity3d.com/Manual/ManualActivationGuide.html](https://docs.unity3d.com/Manual/ManualActivationGuide.html)

- Generate the license request file

```bash
/opt/Unity/Editor/Unity \
  -nographics \
  -batchmode \
  -logFile /dev/stdout \
  -createManualActivationFile
```

- Download the License file using the Request file. [https://license.unity3d.com/](https://license.unity3d.com/)
- Use License file. Unity places License into special directory.

```sh
/opt/Unity/Editor/Unity \
  -nographics \
  -batchmode \
  -logfile /dev/stdout \
  -manualLicenseFile <yourulffile>
```

- It is possible to manually put license file into a directory instead.

```sh
mkdir -p /root/.cache/unity3d
mkdir -p /root/.local/share/unity3d/Unity/
cat "${UNITY_LICENSE_FILE}" | tr -d '\r' > /root/.local/share/unity3d/Unity/Unity_lic.ulf
```

## Running tests from command line

- After Unity has been activated

```sh
# TEST_PLATFORM should be 'editmode' or 'playmode'
/opt/Unity/Editor/Unity \
  -nographics \
  -batchmode \
  -verbose \
  -projectPath $(pwd) \
  -runTests \
  -testPlatform "${TEST_PLATFORM}" \
  -testResults "$(pwd)/${TEST_PLATFORM}-results.xml" \
  -logFile /dev/null \
```