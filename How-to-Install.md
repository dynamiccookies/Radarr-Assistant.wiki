## Prerequisites
- You must have a Radarr server installed and configured
- You must have a web server with PHP 7.4+ installed
  - Enable the PHP zip extension (required for automatic updates)
- Ensure your web server can contact your Radarr server (may need to open the port on your router)
- Ensure your users can access your web server (may need to open the port on your router)
- IFTTT Account (free)
- GitHub Account (free)

## Setup IFTTT Webhooks
Currently, this application requires three IFTTT Webhooks
* movie_added
* movie_readded
* issue

The first two are needed if you're unable to use PHP cURL to call the API on your Radarr server. A future release will test for this functionality and default to use PHP cURL if possible, which would make these webhooks unnecessary. 

The third webhook is required for creating new issues in GitHub. A future release will allow you to disable the need for this webhook if you choose.

This documentation will not walk you through creating the individual IFTTT Webhooks, but it will give you Trigger Names and Action Field values so you can set them up yourself.

### Trigger Name: movie_added
Use If Receive a web request, Then Make a web request

Action Fields:
* URL: http://`<PUBLIC IP ADDRESS FOR RADARR SERVER>`:`<PUBLIC PORT FOR RADARR SERVER>`/api/v3/movie
* Method: POST
* Content Type: application/json
* Additional Headers: X-Api-Key: {{Value1}}
* Body: 
  * `{
    "tmdbId": {{Value2}},
    "monitored": true,
    "qualityProfileId": 1,
    "minimumAvailability": "released",
    "addOptions": {
        "searchForMovie": true
    },
    "rootFolderPath": "<ROOT FOLDER PATH>",
    "title": "{{Value3}}"
}`
  * Your ROOT FOLDER PATH can be found in Radar under Settings -> Media Management -> (bottom of page) Root Folders -> Path 

![image](https://user-images.githubusercontent.com/9450183/193704734-5495d738-2ed7-4758-9357-3ab8a4eaf0d5.png)

### Trigger Name: movie_readded
Use If Receive a web request, Then Make a web request
Action Fields:
* URL: http://`<PUBLIC IP ADDRESS FOR RADARR SERVER>`:`<PUBLIC PORT FOR RADARR SERVER>`/api/v3/movie/command
* Method: POST
* Content Type: application/json
* Additional Headers: X-Api-Key: {{Value1}}
* Body: `{
    "name": "MoviesSearch",
    "movieIds": [{{Value2}}]
}`

### Trigger Name: issue
Use If Receive a web request, Then Create an issue (with the GitHub Applet). 

Will require a GitHub account!

![image](https://user-images.githubusercontent.com/9450183/193705735-dfeb9d4c-4dea-42a0-9749-906279ba2c8d.png)

## Setup Web Server
1. From the [releases](https://github.com/dynamiccookies/Radarr-Assistant/releases) page, download the source code in the format of your choice (default: zip)

![image](https://user-images.githubusercontent.com/9450183/193701756-273b328a-b1aa-42b9-bb14-1261bb208473.png)

2. Unzip/extract the files
3. Open the [`admin/config.php`](https://github.com/dynamiccookies/Radarr-Assistant/blob/main/admin/config.php) file in a text editor
4. Fill in the global variables: `$debug`, `$https`, `$ip`, `$port`, `$radarr_api_key`, `$ifttt_api_key`
    * To find your IFTTT API Key, from your IFTTT home screen, click on your account avatar in the upper right corner, and select My Services, and then click Webhooks. Click the Documentation button, which is next to the Create button.

![image](https://user-images.githubusercontent.com/9450183/193703142-20833422-4e00-4ae8-abfa-b2a64d26d463.png)

5. Upload the files to your web server
    * Ensure the `index.php` file is at the root folder where you want to install the application
6. Navigate to the web address and the page should load

If you run into any problems, please create a [new issue](https://github.com/dynamiccookies/Radarr-Assistant/issues/new).
