# SharpAstro.QHYCCD.SDK

QHYCCD cameras (and the filter wheels they drive) from .NET. The package wraps QHYCCD's native SDK and implements
SharpAstro's `TianWen.DAL` device abstraction, so a QHY camera is driven by the same code that drives a ZWO, Player One,
SVBONY or ToupTek one.

```
dotnet add package SharpAstro.QHYCCD.SDK
```

Up to 2.4 the package was published as `QHYCCD.SDK`, now deprecated in favour of this id (SharpAstro/.github#20). The
assembly and the `QHYCCD.SDK` namespace keep their names.

Platforms: **win-x64, win-x86, linux-x64, linux-arm64, osx-x64, osx-arm64.** NuGet puts the right native library
(`qhyccd.dll`, `libqhyccd.so`, `libqhyccd.dylib`) beside the consumer; QHYCCD ships no win-arm64 or 32-bit Linux build.

## Usage

`QHYCamera` holds the bindings (`ScanQHYCCD`, `OpenQHYCCD`, `GetQHYCCDSingleFrame` and the rest) and the shared handle
bookkeeping. Call `QHYCamera.EnsureResourceInitialized()` once before scanning or opening; it calls `InitQHYCCDResource`
exactly once per process. `DeviceIterator<QHYCamera.QHYCCD_CAMERA_INFO>` enumerates the attached cameras as TianWen.DAL
device infos:

```csharp
using QHYCCD.SDK;

QHYCamera.EnsureResourceInitialized();
foreach (var camera in new DeviceIterator<QHYCamera.QHYCCD_CAMERA_INFO>())
{
    Console.WriteLine($"{camera.Name} ({camera.CustomId})");
}
```

A project that takes this repo by `ProjectReference` (a sibling clone) gets the native library copied beside its own
output, chosen by runtime identifier; the csproj says why.

## Licence

`license.txt`: the .NET binding is MIT; the native QHYCCD SDK binaries (`lib/`) are provided by QHYCCD and subject to
QHYCCD's licensing terms.
