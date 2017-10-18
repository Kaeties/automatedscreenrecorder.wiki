The application is controlled by a DSL text file. The commands 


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
| getItem | -------- |
| highlight | Highlight element on click |
| scrolldown | Scroll down on page |
| scrollup | Scroll up on page |
| enter | Simulates enter key |
| textToSpeech | Generate an mp3 file using AWS Polly |
| audio | --- |
| video | --- |
| upload | Upload video to YouTube |
| quit | Stop application |


Example:

| Command (codeword) | Parameter 1 (variable) |Parameter 2 (type)|
| --- | --- | --- |
| use | chrome | --- |
| open | www.google.com | --- |
| goToAndClick | lst-ib | id |
| input | headwire | --- |
| enter | --- | --- |




## AWS Polly

In order to use Amazon's web service [Polly](https://aws.amazon.com/polly/), go through [this procedure](https://aws.amazon.com/polly/getting-started/) first.

Download and install SDK [here](https://aws.amazon.com/polly/developers/#sdk).


