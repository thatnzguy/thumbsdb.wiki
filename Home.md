Some notes on the thumbs db project

I briefly looked into a episode generator, it requires OAuth2.0 authentication to allow the tool to create a playlist and add to it. I didn't have time to get around to it but it shouldn't be that much more difficult.

A note about timecodes, to get the lists of videos I did something like get the idle thumbs channels playlist id (youtube's channel video lists have a playlist id automatically) and request 50 entries at a time, using the nextToken (or something) to get the next list. Youtube has a limit of 50 videos in a playlist request but provides a token to get the next page.

The playlist api response does not include the video length, so the code that process that was commented out at the bottom. If you request each video individually you can get the length as well to get that last timecode duration. Look into the youtube/google api batch requesting stuff. I couldn't quite figure it out myself.

Some timecodes are buggy, the time is less than the previous in somecases (check the javascript console in your browser). There is also a rare " ; " instead of " : ".

Discussion about project here: https://www.youtube.com/watch?v=eQTgfL5BWA8&t=52m38s