# com.meta.xr.sdk.core — Linux compile fix

Unofficial fork of [Meta XR Core SDK](https://developers.meta.com/horizon/downloads/package/meta-xr-core-sdk/)
version **85.0.0** with a small workaround for a compile error that prevents
the package from building when Unity Editor runs on **Linux**.

> **Not affiliated with Meta Platforms, Inc.** Original copyright belongs to
> Meta. The original `LICENSE.md` and `NOTICE.txt` apply to all imported code.
> This fork only adds the minimum change required to make the package compile
> on Linux hosts; all upstream functionality is preserved unchanged.

## The bug

In `Editor/MetaXRSimulator/Installer.cs`, the function `DownloadXRSimInstaller`
declares the local variable `downloadedInstallerPath` inside a
`#if UNITY_EDITOR_WIN / #elif UNITY_EDITOR_OSX` block but uses it *outside* the
`#endif`. On Linux (`UNITY_EDITOR_LINUX`) neither branch is active, so the
variable is never declared and the file fails to compile with:

```
error CS0103: The name 'downloadedInstallerPath' does not exist in the current context
```

This breaks the build of any Unity project that depends on this package while
running Unity Editor on Linux — even though Unity Editor itself supports Linux
officially.

## What this fork changes

Exactly one file. See the single fix commit for the full diff. Summary:

```diff
 #elif UNITY_EDITOR_OSX
     var downloadedInstallerPath = Path.Combine(..., $"meta_xr_simulator.dmg");
+#else
+    // Meta XR Simulator is only distributed for Windows / macOS. This
+    // function is never invoked at runtime on Linux, but the variable
+    // must be declared for the file to compile under UNITY_EDITOR_LINUX
+    // (upstream SDK bug — the original #if/#elif had no Linux branch).
+    var downloadedInstallerPath = string.Empty;
 #endif
```

The Meta XR Simulator that `DownloadXRSimInstaller` would download is itself
only distributed for Windows and macOS, so the function is never invoked at
runtime on Linux. Declaring the variable as `string.Empty` in an `#else` branch
is enough to make the file compile without changing any runtime behavior on
Windows or macOS.

## Usage

In your Unity project's `Packages/manifest.json`, add the package pointing at
this fork (this overrides the version that would otherwise come from Meta's
official UPM registry):

```json
{
  "dependencies": {
    "com.meta.xr.sdk.core": "https://github.com/adremides/com.meta.xr.sdk.core.git#85.0.0-linux-fix"
  }
}
```

Then in Unity: `Window → Package Manager → Refresh`, or close and reopen the
project. Unity will fetch this fork instead of the official package.

If you previously had the broken version cached, also delete
`Library/PackageCache/com.meta.xr.sdk.core@*` from your project so Unity
re-resolves cleanly.

## Why a fork instead of upstreaming to Meta

The Meta XR SDK is distributed as a binary UPM package on
`packages.unity.com` and is not currently open to community pull requests.
A bug report has been filed in Meta's developer community — this fork is a
stopgap until an official fix ships.

If you find this useful or have a related upstream issue link, please let me
know via the repository issues.
