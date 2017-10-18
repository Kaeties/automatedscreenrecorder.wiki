## Overview on how to create the screencast:

1. Download and install JDK
1. Download browser driver
1. Download and install FFmpeg (optional for video & audio merge)
1. Set up an AWS Account (optional for text to speech service)
1. Create YouTube account (optional in case you want to upload video to YouTube)
1. Create and edit DSL textfile
1. Run .jar file with arguments in command prompt


---

## Getting started
1. **Install Java on your computer**
   Download and install the Java Software Development Kit (JDK):
   [Java Development Kit](www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)


1. **Download browser driver**
   Download the driver for one of the supported browsers:

   [Selenium components](http://www.seleniumhq.org/download/) for Google Chrome and Mozilla Firefox


1. **Install FFmpeg to merge audio & video:** 
   [FFmpeg](https://www.ffmpeg.org/)


---
## AWS Polly

In order to get to know and use Amazon's web service [Polly](https://aws.amazon.com/polly/), visit the [AWS Documentation](http://docs.aws.amazon.com/polly/latest/dg/what-is.html). Setting up an [AWS Account](http://docs.aws.amazon.com/polly/latest/dg/setting-up.html) and creating a user is mandatory for you to use the service. After successfully signing up, look for your AWS AccessKeyID and your AWSSecretKey. You'll need the credentials to [connect the SDK to Amazons Services](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html).


---
## DSL file

In order to navigate through the page, it is possible to search, identify and select elements through **xpath**, **id** and **name**.


| Command | Description |
| --- | --- |
| start | Start recorder |
| stop | Stop recorder |
| use | Define which browser to use (Google Chrome or Mozilla Firefox |
| open | Open URL |
| click | Click on element |
| goTo | Move mousepointer to element |
| goToAndClick | Move mousepointer to element and click |
| dragAndDrop | Drag and drop function |
| input | Textfield input |
| rightclick | Rightclick element |
| doubleclick | Doubleclick element |
| getItem | Select item after rightclicking element |
| highlight | Highlight element on click |
| scrolldown | Scroll down on page |
| scrollup | Scroll up on page |
| enter | Simulates return key to submit |
| returnKey | Simulates return key for line break |
| textToSpeech | Generate an mp3 file using AWS Polly |
| audio | Defines path where the audio file is located |
| video | Name of videofile and location of ffmpeg bin folder in order to merge audio and video |
| upload | Upload video to YouTube |
| quit | Close browser |


Example:

| Command (codeword) | Parameter 1 (variable) |Parameter 2 (type)|
| --- | --- | --- |
| use | chrome | --- |
| open | www.google.com | --- |
| goToAndClick | lst-ib | id |
| input | headwire | --- |
| enter | --- | --- |



---
## Run program

The best way to start the program is using the command prompt, as you'll need to provide the path to your browser driver and your DSL file.







