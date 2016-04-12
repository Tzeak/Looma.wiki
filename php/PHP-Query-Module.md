The Query module is designed to provide a server-side module which the HTML Search Module and the HTML Filter Module can access.

###Query Module Definition
* Search/Filter Algorithm
* Query MongoDB using relevant search parameters

###Return to Front-End App
* Array of JSON objects (one object for each piece of content)
* JSON Object contains:
 * Thumbnail
 * Title
 * Book & Grade
 * Medium info (mp3, mp4, pdf)
 * Mongo Object Id

###Understanding the codes
* Example: 2EN03 (In Activities)
 * 2 - Grade Level (2)
 * EN - Subject (M -> Math, S -> Science, SS -> Social Studies, EN -> English)
 * 03 - Section of Textbook that it's in
 * After (.) - Chapter number in that unit
