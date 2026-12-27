# Bring back the Windows taskbar when Smooth keeps crashing

If Smooth crashes after running for more than a minute, it gets one normal restart. If it crashes early or crashes again during that retry, it opens in safe mode and leaves the taskbar and shortcuts with Windows. Quit Smooth and run `smooth --resume` when you want to retry normal startup.

This builds on [#878](https://github.com/fursonek/smooth/pull/878). It keeps the existing watcher and adds a profile-local safe mode marker.

![Smooth opens in safe mode and the Windows taskbar returns](automatic-safe-mode.png)

![Smooth retries once, opens in safe mode, then resumes and quits cleanly](automatic-safe-mode.gif)

The image and GIF illustrate the isolated Windows test. I let Smooth run for over a minute before each of two panics. It restarted normally after the first, entered safe mode after the second, and restored the Windows taskbar. I then ran `--resume` and quit normally. Smooth stayed closed and the Windows taskbar stayed visible.

The full workspace suite passed with 282 tests and three skipped. Clippy passed too.
