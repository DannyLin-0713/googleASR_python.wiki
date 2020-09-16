The step of the successful sound-to-text in google cloud can be divided into 2 parts: get the mission code then use this mission code to search the transaction progressing and result <br>

This article will introduce the first step of google sound-to-text api <br>


***


There are 2 audio-source-types: base64 and cloud-storage path of google cloud sounds-to-text functions <br>
Therefore, this page will demonstrate these 2 types respectively. <br>
In this page, all code type of audio will be assumed as FLAC


***

**1. cloud-storage-path data source <br>**
This type of audio-source can be used in long and short audio-to-text<br>
the following image is the whole code of this application<br>

<a href="https://imgur.com/Slbdfy6"><img src="https://i.imgur.com/Slbdfy6.png" title="source: imgur.com" /></a> <br>

This script can be divided into 4 parts: <br>

* first part is importing required lib <br>
* second is collecting the value of the key in api-json <br>
* thrid is the component and content of api-json <br>
* fourth is the api result demonstration, which means the user can get mission code in this part <br>

**First part** <br>
Import requests and json in this script first <br>
(basee64 is not required in cloud-storage-datasource script) <br>
requests is for API, json is for the content of API request <br>

**Second part** <br>
Collect the value of key in json we will send to API <br>
AuthoID: is the authorization key of your google account, this part is required to confirm to cost quota in which google account, str <br>
audio_name: must type the audio file name in your cloud storage, str <br>
channel_num: channel number of the audio file, int

**Third part** <br>
Three components must be confirmed in this part: url, requestData and headers <br>
Then put in requests-POST module -> requests.post($components) to achieve the api-requests <br>

**Fourth part** <br>
just check the api request is successful or not <br>
If it is successful, return the result content. <br>
Due to python seen JSON type as dictionary, the scripts use the method of dictionary-value taking to get the mission code <br>
$dictionary[key] <br>

please save this mission code, it is required to search the progessing and result of mission <br>
<a href="https://imgur.com/PJGqTWv"><img src="https://i.imgur.com/PJGqTWv.png" title="source: imgur.com" /></a> <br>


***

**2. local base64 data source <br>**

there are not so many differences between 2 different types of data source <br>

<a href="https://imgur.com/3SO8jQP"><img src="https://i.imgur.com/3SO8jQP.png" title="source: imgur.com" /></a> <br>

Just add <br> 
1 line for collect the audio file name in the same path of the script <br>
1 line for read the audio file then encode to base64 and <br> 
change content in requesData to the varaible of audio base 64 <br>
