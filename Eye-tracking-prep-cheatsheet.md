## Before the participant arrives

* Turn on app and test it
   * `ssh neis@cs-u-grace.cs.umn.edu`
   * `cd reader_engagement_app`
   * `docker-compose up -d`
   * `sudo ufw allow http`
   * `sudo ufw delete allow http`
* Start Track on Windows PC and test calibration
* Open consent forms
   * [1](https://redcap.ahc.umn.edu/surveys/?s=9YREWFRMLHHRTPKT)
   * [2](https://redcap.ahc.umn.edu/surveys/?s=JMCCEEMCPXHTD9P4)
* Open WebLink 
* Check that the 16 mm lens is in place and the connection to EyeLink is working. Do an initial lens focus on self
* Make sure monitor dimensions are set

## When they arrive

* Seat comfortably
* Measure the distance from top and bottom of screen and from eye tracker to monitor
* Instruct to fill out consent and demographic info form
* Place sticker on forehead
* Start Weblink trial and calibration

## Shortcuts

* Change Illuminator strength: I
* Help: F1
* Change to Manual accept on calibration (if calibration is failing for one point): Y

## Troubleshooting

* Check lens focus
* Change illuminator strength
* Check viewing angle
* Adjust seat height or monitor height
* Adjust angle of eye tracker

## Help

* [SR Research EyeLink Manual](https://www.sr-support.com/attachment.php?aid=714)
* [Calibration troubleshooting guide](https://www.sr-support.com/thread-241.html)

## Retrieve logs
`scp neis@cs-u-grace.cs.umn.edu:’/home/neis/reader_engagement_app/backend/logs/*’ ~/Documents/UofM/NLP/narrative/logs/`
