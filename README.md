
# RandomTube

RandomTube is a simple web page that lets you discover random, hidden videos on YouTube with under 100,000 views. I made this in an hour so it probably isn't amazing. Fun tiny project to pratice CSS, JS, and HTML (yes I know it's bad practice to put it all in one file, hush, i just didn't care.)

## I AM NOT RESPONSIBLE FOR ANY WEIRD VIDEOS THAT MAY SHOW UP!!

## Features

• Finds small videos using randomized search terms.
• Filter by release year range, language, or genre.
• Automatically filters out popular viral videos.

## About the API

This project connects directly to the YouTube Data API v3 to search for content and pull video view counts.
• API Key: The project relies on an API_KEY string pasted inside the JavaScript code to authorize requests.
• Quota Limits: The YouTube API limits how many requests you can make per day for free.
• Limitations: Because the API has strict search limits, combining too many filters at once might occasionally result in a "video not found" message.

## How to Use

1. Download the code as an index.html file.
2. Create a Youtube Data API v3 key and replace the "insert api key" line
2. Open the file in any web browser.
3. Select your filters and click "Go down the rabbit hole".


(If it's not working try using live server in vscode by Ritwick Dey)

--Created by Rosary Digital# randomtube
