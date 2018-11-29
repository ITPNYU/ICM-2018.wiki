## Guidelines

A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do the assignment.
2. Contribute a question.
3. Post documentation in the form of a blog post.  Ideally something visual, some written thoughts, and code.  If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!).

## Allison's in-class examples

I save all of my in-class p5js examples in the web editor. [You can see a full list here](https://alpha.editor.p5js.org/allison.parrish/sketches).

## How to turn in your homework assignments

Assignments are due *before class begins* each week. I will not give credit for assignments that are turned in late. Keeping in mind that I want you to succeed, and that the material can sometimes be challenging, I *infinitely* prefer inchoate or tentative work to work that is turned in late.

[Use this form](https://goo.gl/forms/7xGyDxVh6dutjfZa2) to turn in your homework assignments.

The spreadsheet with everyone's responses is [here](https://docs.google.com/spreadsheets/d/17soZEE2ou-24gqixFlsYuk-rta1eiGHyDhXY37wz30Y/edit?usp=sharing).

## Week 1: Introduction and drawing

Make sure to set up the following:

* Sign up for [a p5.js web editor account](http://editor.p5js.org)
* Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)

### Assignment

* Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Elegant Composition](https://alpha.editor.p5js.org/projects/SyzYISCi)
* Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2016/wiki/Inspiration). In the same post (or a new one), document the process of creating your sketches.  What pitfalls did you run into?  What could you not figure out how to do?  How was the experience of using the web 
editor?  Did you post any issues to github?

### Resources

* [Week 1 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/01_intro.md)

### Read and watch for next week

* *Before doing the homework:* [Videos 1-7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
* *After doing the homework:* [Videos 2.1-2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) 
* If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.

## Week 2: Animation, variables

### Review

[Week 2 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/02_animation.md) with links to tutorials, videos and examples.

Allison's notes:

* [JavaScript in the console](http://creative-coding.decontextualize.com/browser-console/)
* [First steps](http://creative-coding.decontextualize.com/first-steps/)
* [Expressions, variables and loops](https://creative-coding.decontextualize.com/expressions-variables-and-loops/)
* [Interaction](https://creative-coding.decontextualize.com/interaction/) (for `mouseX` and `mouseY`)
* [Changes over time](https://creative-coding.decontextualize.com/changes-over-time/) (for "Changing variables over time")

### Assignment

Create a sketch that includes (all of these):

* One element controlled by the mouse.
* One element that changes over time, independently of the mouse.
* One element that is different every time you run the sketch.

You can choose to build off of your week 1 design, but I might suggest starting over and working with one or two simple shapes in order to emphasize practicing with variables.  See if you can eliminate all (or as much as you can) hard-coded numbers from the sketch.

### Read and watch for next week

Video:

* Conditionals [3.1 - 3.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
* Loops [4.1 - 4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)

Example code:

* Video Examples: [3.1-4.2](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* Getting Started with p5 Examples: [04, 05, 06, 08](https://github.com/lmccart/gswp5.js-code).
* Learning Processing Examples: [chp03-06](https://github.com/shiffman/LearningProcessing-p5.js)
* [Animation examples from ICM 2015](https://github.com/ITPNYU/ICM-2015/tree/master/02_animation)

Getting Started with p5.js:

* Read Chapters 5 (Response) and 8 (Motion).
* Read the 2nd half of Chapter 4 on Loops (starting from Example 4-5 thru 4-13).
* If you're interested, read Chapter 6 on Translate, Rotate and Scale. 

## Week 3: Conditionals and loops

### Review

[Week 3 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/03_interaction.md) with links to tutorials, videos and examples.

Allison's notes:

* [Expressions, variables and
  loops](http://creative-coding.decontextualize.com/expressions-variables-and-loops/)
* [Interaction](http://creative-coding.decontextualize.com/interaction/)
  (scroll down for relational expressions and conditionals)

### Assignment

Create an interactive artwork that implements the concept of repetition with
variation. Use at least one `for` loop. Your artwork should also incorporate an
interactive interface element of your own design. For this assignment, work in
pairs. Write a blog post with a link to your sketch and a description of your
experience. Things to try:

* Make a rollover, a button, or a slider from scratch. Compare your code to
  the examples in "Examples" below. Later we'll look at how this compare to
  interface elements we'll get for free from the browser.
* Create an algorithmic design with simple parameters. (One example is
  [10 PRINT](htt://10print.org/), see: [10PRINT
  example](https://alpha.editor.p5js.org/projects/rkHKL962)). Make your
  interface element control the appearance or behavior of the algorithmic
  design.
* When working in teams, try working separately and then combining your work
  together. Overlay your sketches, or have the interface element you created
  control your partner's algorithmic design (and vice versa). Trade sketches
  and riff on your partner's work. Or, sit next to each other at one keyboard
  and take turns coding while looking over each other's shoulder.

### Inspiration

* [10 PRINT](https://www.youtube.com/watch?v=m9joBLOZVEo) ([Shiffman's sample
  implementations in
  p5.js](https://gist.github.com/shiffman/e683b93f5600dbb7495f)); ([video by
  Casey Reas](http://reas.com/yesno_s2/))
* [Casey Reas Process 6](http://reas.com/p6_images1_p/)
* [Gerhard Richter Color
  Charts](https://www.gerhard-richter.com/en/art/paintings/abstracts/colour-charts-12)
* [Taroko Gorge by Nick Montfort](http://nickm.com/taroko_gorge/)
* [Repetition with variation mood
 board](https://www.google.com/search?q=repetition+with+variation&safe=off&source=lnms&tbm=isch).
* [Vera Molnar](http://www.seniorandshopmaker.com/exhibitions/2015/3/18/vera-molnar-regarding-the-infinite)

### Read and watch for next week

* [Videos 5.1–5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series.
* Getting Started with p5.js chapters 9-10

## Week 4: Functions and objects

### Review

[Week 4 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/04_functions.md) with links to tutorials, videos and examples.

Allison's notes:

* [Transformations and functions](http://creative-coding.decontextualize.com/transformations-and-functions/)
* [Arrays and objects](http://creative-coding.decontextualize.com/arrays-and-objects/)
* [Functions](http://creative-coding.decontextualize.com/functions-continued/)

### Assignment

Re-work an existing assignment, using functions to compartmentalize your code. Write at least one function that takes parameters and one function that has a return value. If your existing assignments already make use of functions, or if you don't want to build on existing work, feel free to make a new experiment from scratch. Goals and things to try:

* Break code out of `setup()` and `draw()` into functions.
* Use a function to draw a complex design ([like this](https://alpha.editor.p5js.org/projects/rylf4S5K6)) multiple times with different arguments.
* Write a function to that returns the result of a mathematical operation that you need to do several times in your code.  
* Reorganize "groups of variables" into objects.
* If you are feeling ambitious, try embedding a function into an object.

### Read and watch for next week

* [Videos 6.1-6.3, 7.1-7.7, 16.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
* Getting Started with p5.js chapters 10-11

Examples:

* [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
* [Video Examples for Objects and Arrays](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
* [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

## Week 5: Objects and arrays

### Review

[Week 5 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/05_objects.md) with links to tutorials, videos and examples.

Allison's notes:

* [Arrays and objects](http://creative-coding.decontextualize.com/arrays-and-objects/)
* [Objects with methods](http://creative-coding.decontextualize.com/objects-with-methods/)
* [Classes as object factories](https://creative-coding.decontextualize.com/object-factories/)

### Assignment

Arrays and objects allow you to do something new with your programs: keep track
of user action over the course of your sketch's execution. For this week's
assignment, create a sketch that takes advantage of your new skills. The sketch
should allow the user to use clicks, key presses, etc. to add new elements to
the scene (and potentially to remove them later). Your sketch should use an
*array of objects*. (Using a constructor function or the `class` syntax is optional.)

### Read and watch for next week

* [Videos 8.1-8.16](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX) (Focus on videos 8.1-8.9.)
* p5.dom section of Chapter 13 in Getting Started with P5.js
* [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)

## Week 6: Document object model (DOM), HTML, CSS

### Review

[Week 6 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/06_dom.md) with links to tutorials, videos and examples.

Allison's notes:

* [Classes and objects](http://creative-coding.decontextualize.com/object-factories/)
* [Browser controls](http://creative-coding.decontextualize.com/browser-controls/)
* [The Elements of HTML](http://hypertext.decontextualize.com/elementary/)
* [CSS with Style](http://hypertext.decontextualize.com/css-with-style/)
* [Your position is clear](http://hypertext.decontextualize.com/your-position-is-clear/)

See also:

* [Shawn's introduction to serial communication with p5.js](https://github.com/ITPNYU/ICM-2017/wiki/Getting-Started-with-Serial-and-p5.js) (links to Tom's very nice video)
* [Tutorial: Intro to HTML and CSS](https://github.com/processing/p5.js/wiki/Intro-to-HTML-and-CSS)
* [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)
* [p5.js DOM library videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* Chapter 13 in Getting Started with P5.js
* [p5.js dom reference](http://p5js.org/reference/#/libraries/p5.dom)
* [CSS reference](http://www.blooberry.com/indexdot/css/propindex/all.htm)
* [Learn Layout](http://learnlayout.com/): a great guide to writing CSS

### Assignment

Create a sketch that it uses HTML controls (like buttons, sliders, text input
fields) as a means of modifying the sketch's behavior in real time. (You can
adapt a previous homework assignment for this if you'd like.) BONUS:
Incorporate an HTML control from p5.dom that we didn't talk about in class.
Alternatively or in addition, use p5.dom to modify other elements on the page
(these elements could be added by hand in index.html or dynamically added by
your code.)

### Read and watch for next week

Please watch the following videos:

* [Videos 10.0-10.10](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r)
* [Pick 1 of the APIs to learn about from videos 10.8 to 10.12](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r)

Read Chapter 12 in *Getting Started with P5.js* for more details.

Review and [contribute to this wiki list of data sources](https://github.com/ITPNYU/ICM-2018/wiki/Data-Sources) in
anticipation of in-class exercises next week.

To read:

* [p5.js tutorial on loading external data](https://github.com/processing/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON)
* [Art and the API](http://blog.blprnt.com/blog/blprnt/art-and-the-api), Jer Thorp 

## Week 7: Working with data

### Review

[Week 7 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/07_data.md) with links to tutorials, videos and examples.

Allison's notes:

* [CSV files](http://creative-coding.decontextualize.com/csv-files/)
* [Getting data from the
  web](https://gist.github.com/aparrish/9ee0dcb3c9c74f4e3e90#Getting-data-from-the-web)
  (just this section, ignore stuff before and after, it's for Python, not
  Javascript!)

See also:

* [Loading external files](https://github.com/processing/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON)
* [More about data and APIs](http://shiffman.net/a2z/data-apis/)

[Here's the CSV we used in
class.](http://static.decontextualize.com/PRSA-adapted-aparrish.csv)

### Assignment

Create a sketch that loads external data (whether from an existing file or
through a web API). Interpret this data visually or interactively.

Look here for potential data sets:

* [Datasets Subreddit](https://www.reddit.com/r/datasets/)
* [NYC Open Data](https://nycopendata.socrata.com/)
* [Data.gov](http://www.data.gov/)
* [ProgrammableWeb](http://www.programmableweb.com/)
* [List of open APIs](http://en.wikipedia.org/wiki/List_of_open_APIs)
* OpenWeatherMap - http://openweathermap.org/API
* NYTimes - http://developer.nytimes.com/
* The Guardian - http://www.theguardian.com/open-platform
* flickr - https://www.flickr.com/services/api/
* MTA - http://web.mta.info/developers/developer-data-terms.html#data
* Foursquare - https://developer.foursquare.com/
* [Museum APIs list](http://museum-api.pbworks.com/w/page/21933420/Museum%C2%A0APIs)
* [Cornell bird data](https://confluence.cornell.edu/display/CLOISAPI/eBird-1.1-RecentNearbyObservations)
* [Corpora project](https://github.com/dariusk/corpora/)

### Read and watch for next week

* [Videos 10.1-10.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig)
* [Videos 11.1-11.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW)
* Chapter 7 in Getting Started with P5.js

## Week 8: Video and sound

### Review

[Week 8 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/08_media.md) with links to tutorials, videos and examples.

Allison's notes:

* [Media: Images and sound](http://creative-coding.decontextualize.com/media/)
* [Working with video](http://creative-coding.decontextualize.com/video/)

See also:

* Chapter 7 in Getting Started with p5.js.
* [p5.js sound tutorials](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW)
* [p5.js video and pixels tutorials](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig)
* [p5.sound reference](http://p5js.org/reference/#/libraries/p5.sound)
* [Video/capture: p5.MediaElement reference](http://p5js.org/reference/#/p5.MediaElement)

As always, all in-class examples can be browsed [here](https://alpha.editor.p5js.org/allison.parrish/sketches).

Media used in class:

* [transit.mov](http://static.decontextualize.com/transit.mov) (swiped from Shiffman's examples) 
* ["I was wrong"](http://creative-coding.decontextualize.com/sketches/iwaswrong.mp4)
* Kitty: [JPEG version](http://creative-coding.decontextualize.com/sketches/kitty.jpg) and [PNG version](http://creative-coding.decontextualize.com/sketches/kitty_transparent.png) ([original, used under creative commons license](https://www.flickr.com/photos/makoto-suzuki/8750156403))
* [Filet-O-Fish](https://commons.wikimedia.org/wiki/File:Filet-O-Fish_transparent.png)
* [Meow](http://creative-coding.decontextualize.com/sketches/meow.mp3) ([source](https://freesound.org/people/Yoyodaman234/sounds/156643/))
* [Kick](http://creative-coding.decontextualize.com/sketches/kick.mp3), [snare](http://creative-coding.decontextualize.com/sketches/snare.mp3), [hihat](http://creative-coding.decontextualize.com/sketches/hihat.mp3)

### Assignment

Create a sketch that uses external media. Once you've mastered the basics by
making prototype sketches that play sounds, draw images to the screen, scrub
video, etc., think a bit more deeply about how the *data* in the media can be
used, beyond its most evident affordances. Interpret the media accordingly.
BONUS: *Don't* make a video mirror or a sound board.

Examples:

- Video
    - [Basic Video Capture](https://alpha.editor.p5js.org/icm/sketches/rkmkoUTaW)
    - [Photobooth](https://alpha.editor.p5js.org/icm/sketches/Sy6QiI6ab)
    - [Movie playback](https://alpha.editor.p5js.org/projects/Hks-DtA1x)
    - [Slitscan](https://alpha.editor.p5js.org/icm/sketches/ryYqoI6pW)
    - [Brightness mirror](https://alpha.editor.p5js.org/icm/sketches/SyeOs86a-)
    - [Checkbox mirror](https://alpha.editor.p5js.org/icm/sketches/SkNnoIT6Z)
    - [kinectron](http://alpha.editor.p5js.org/projects/S1e05_AJe)
    - [More from Learning Processing](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp16_video)
    - [More from video tutorials](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js_video)
* Sound
    - [play and pause music](https://alpha.editor.p5js.org/projects/Sy_UotCye)
    - [sound synthesis](https://alpha.editor.p5js.org/projects/BJpSZ9Cyg)
    - [major scale](https://alpha.editor.p5js.org/projects/rJ-yV90Jx)
    - [mic input](https://alpha.editor.p5js.org/icm/sketches/SkiKjDTaZ)
    - [FFT Spectrum](http://alpha.editor.p5js.org/icm/sketches/Bk43svaaZ)
    - [More from Learning Processing](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp20_sound)
    - [More from video tutorials](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js_sound)

Further reading:

* [Learning Processing video tutorials](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp16_video)
* [Learning Processing sound tutorials](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp20_sound)

Inspiration

* [Camille Utterback](http://camilleutterback.com/category/projects/)
* [Mileece](https://vimeo.com/mileece)
* [Golan Levin](http://www.flong.com/projects/)
* [Zach Lieberman](http://thesystemis.com/projects/)
* [Danny Rozin](http://www.smoothware.com/danny/)
* [Nam June Paik](https://www.youtube.com/results?search_query=nam+june+paik)

### Read and watch for next week

On machine learning.

* [Watch Videos 1-6](https://www.youtube.com/watch?v=jmznx0Q1fP0&feature=youtu.be&list=PLRqwX-V7Uu6YPSwT06y_AEYTqIwbeam3y)
* [Run Examples](https://github.com/ml5js/ml5-examples/tree/master/p5js)
* [Intro to Machine Learning](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/09_ml.md)
* [ml5.js](https://ml5js.org/)

## Week 9: Machine learning

### Review

[Week 9 curriculum outline](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/09_ml.md) with links to tutorials, videos and examples.

Notes TK.

### Review for next week

* [Text and type](http://creative-coding.decontextualize.com/text-and-type/)
* [Intro to RiTa.js](http://creative-coding.decontextualize.com/intro-to-ritajs/)

### Final project advice

Your final project should demonstrate mastery of the technical content of the
class. You should develop an idea that is of interest to you and serves to
advance your own research or artistic practice. Some advice:

* Make the smallest project possible (but no smaller). Be mindful of your own
  capabilities and the amount of time you can reasonably devote to the project. A
  smaller project that works well and clearly expresses an idea or proves a point
  is much better than an incomplete attempt at a larger project.
* Consider your audience. Who are you making the project for? How do you expect
  your audience to interact with your piece? What will their experience be like?
  Think about making a project intended just for you, or for a friend, or a small
  community. You don't have to make something intended for a general audience.

Keep in mind that you are encouraged to collaborate on your final project. You
can do this with anyone in any ICM section. You can also combine your project with
your final project for Physical Computing (or another class). In either case, make
sure it's clear from your documentation who your collaborators are and what other
classes you're targeting with the project.

### Final project proposal

For next week, create a proposal for your final project. Be prepared to present
for a few minutes on your idea, preferably with visual aid. Show us your
inspirations or make a prototype (even if it's just on paper). Have an idea for
a title in mind. Document your proposal on your blog and post a link to it below.

[Here are some sample final project proposals](https://github.com/ITPNYU/ICM-2017/wiki/Final-Project-Examples).

## Week 10: ICM Madness Workshop

## Week 11: Other topics

Text and type notes:

* [Text and type](http://creative-coding.decontextualize.com/text-and-type/)
* [How to use a font from Google Fonts](https://alpha.editor.p5js.org/projects/ByyxP7Gbe)
* [Intro to RiTa.js](http://creative-coding.decontextualize.com/intro-to-ritajs/)

We'll likely continue on these topics next week.  As always, in-class examples
can be accessed [here](https://alpha.editor.p5js.org/allison.parrish/sketches).

Review for next week: [Javascript at the command
line](http://creative-coding.decontextualize.com/node/). Prepare by downloading
[NodeJS](https://nodejs.org/en/) and [Brackets](http://brackets.io/).

## Week 12: Beyond p5.js

Notes TK.

## Final Project Documentation

* Final project presentations are December 6th, 2018. In class presentations will be approximately 7 minutes each, I will be strict about the time.
* Please post your final project documentation to your blog and turn it in using the homework submission form. This is due December 13th, 2018. (But sooner is better!)
* It's up to you to figure out how to best document your project, here are some guidelines if you aren't sure what to include.
    * Title
    * Brief written description
    * Visual Documentation: sketch running online, images, video, etc.
    * References: links to related projects, code samples, etc.
    * Source code (please cite your sources in the code comments)

