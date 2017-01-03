# File location

The settings file must be located in the same folder as the main binary:
![Screenshot](http://i.imgur.com/W4tmF63.png)

BandcampDownloader will automatically read your settings if the file exists. If not, it will use the default values for the application. Click on the "save settings" button in order to save the current window settings to the file, or to create the file if it doesn't already exist:
![Screenshot](http://i.imgur.com/RcyTKIz.png)

# Content

You can edit the file manually if needed. Particularly, you will need to modify the file if you want to change these settings, as they are not present in the GUI:

* `"DownloadMaxTries": 10`

  This is the maximum number of tries BandcampDownloader will perform to download a song if it fails. After it reaches that number, the song simply won't be downloaded.
* `"DownloadRetryCooldown": 0.0` (seconds)

  `"DownloadRetryExponential": 1.0`

  These settings are used to control the exponential back-off mechanism. After each song download failure, BandcampDownloader can wait for a specific time before trying again to download the song in order to avoid tickling the Bandcamp anti-spam filter.
The formula used to compute the time to wait before trying again a download is the following: `DownloadRetryCooldown * (DownloadRetryExponential ^ TryCount)`

  The default values shown here will make the application run without using any back-off mechanism, all downloads will be done without waiting between each try.

  If you want to use the exponential back-off algorithm, the following values are recommended:
  * `"DownloadMaxTries": 7`
  * `"DownloadRetryCooldown": 0.2`
  * `"DownloadRetryExponential": 2.0`

*References: comments by @ajsnyde on [#13](https://github.com/Otiel/BandcampDownloader/issues/13)*