Since it is funded through the National Science Foundation, DigiPack is intended to provide research insights into how users manage connectivity in challenged network environments and how opportunistic services and content delivery can enhance student learning. 
We provide research insights through the collection of various data via the DigiPack Server and DigiPack App. We describe what data is collected as well as when and where data is collected below:

| Data          | Description   | Where Collected | When Collected | Where Stored |  Implemented |
| ------------- | ------------- |---------------- | -------------- | ------------ | ------------ |
| iperf traces  | [Basic network QoS performance as measured to DigiPack Server and other iperf servers](https://www.chromium.org/chromium-os/how-tos-and-troubleshooting/debugging-3g) | App | Every 10 minutes while Chrome OS is running. | DigiPack external HD | Yes |
| Web \& App Activity Logs | [Log of websites and apps accessed and metadata about the access](https://support.google.com/websearch/answer/54068?co=GENIE.Platform%3DDesktop&hl=en) | App | Always (Stored on the hour)| DigiPack external HD| Yes |
| Chrome OS Device Logs | [Chrome OS System logs](https://support.google.com/chrome/a/answer/6270826?hl=en#zippy=%2Cexamine-the-logs-with-log-analyzer%2Cread-the-logs-manually) | App | Always (Stored on the hour) | DigiPack external HD | No |
| Proxy access logs | Logs of when clients access the server and what they are accessing | Server | Always (Stored on the hour) | DigiPack Server Log Directory | Yes |
| Device location | [GPS coordinates of estimated location for Chrome OS device](https://support.google.com/chromebook/answer/142065?co=GENIE.Platform%3DDesktop&hl=en-GB) | App | Every 30 minutes. If no network connection is found to access Location Services, feel free to log the previous location as the current location and note in the log that you are offline and using the previous location. | DigiPack external HD | Yes |
| Traceroute | [Logs at the network path to the DigiPack server](https://www.chromestory.com/2011/04/chromebook-traceroute/) | App | Every 30 minutes. If no network connection is found, note that there is no route to host. | DigiPack external HD | Yes |


## Useful Tips for Developers and Users
Many of these data collection utilities may only be accessible in [Chrome Developer Mode](https://www.chromium.org/chromium-os/how-tos-and-troubleshooting/debugging-3g).

[Cron jobs on Chrome OS](https://stackoverflow.com/questions/29722456/cron-and-crouton-chromebox)

## Notes
In order to automatically obtain the ChromeOS Device Logs, we need to run a manual script due to complications in how Crouton, Linux Shell, and crosh are set up. Since this is a low-level requirement, we are proceeding without collecting these logs (7/28/2021).