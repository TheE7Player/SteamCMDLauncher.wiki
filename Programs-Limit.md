# Program Limits

## Limit 1 - Reading the pipelines in `SteamCMD`
Sadly due to how SteamCMD output streams work, SteamCMDLauncher is unable to get the upload or download state of any application. This is because the update/download process is not sent to the output buffer, of which `Process` depends on to get output.