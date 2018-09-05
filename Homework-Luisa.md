### Guidelines
A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do the assignment.
2. Contribute a question.
3. Post documentation in the form of a blog post.  Ideally something visual, some written thoughts, and code.  If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!).

## Week 1
* RESOURCES FROM CLASS:
   - [History of Programming Languages](http://www.pfnp.me/wp-content/uploads/2012/11/programming-language-history2.png)
   - [Influence Map of Programing Languages](https://www.google.com/search?q=influence+map+of+programming+languages&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjWzoju_5TdAhVyhuAKHeuiAQMQ_AUICigB&biw=1468&bih=960#imgrc=t_LPqMzom08u_M:)
   - [Popular Languages Today](https://www.computerscience.org/resources/computer-programming-languages/)
   - [Josef Albers Example](https://editor.p5js.org/projects/H1vt4-oi)
   - [The Brilliance of Dward Fortress](https://www.nytimes.com/2011/07/24/magazine/the-brilliance-of-dwarf-fortress.html?_r=0)
   - [Introduction to the p5 Editor](https://www.youtube.com/watch?v=x1rJJRVTpAI&feature=youtu.be)

* SET UP:
   - Sign up for [a p5.js web editor account](http://alpha.editor.p5js.org)
   - Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.

* DO:
   - [Complete this quiz](https://docs.google.com/document/d/1F6PVyxNx2sRPI8GI4rvksNGhoJ_aEyADzaTKOs-uN8s/edit?usp=sharing). Our weekly quizzes become the basis for the next class. You must be logged in with your NYU account to access the quiz.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2017/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - [Videos 1.1 - 1.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) -- note these were a couple years ago and reference a different desktop editor which we are no longer using.
   - After you do your homework, watch 2.1 - 2.3 to preview next week's discussion.
   - If the YouTube ads / format bother you, please contact Daniel Shiffman for a link to a shared google drive folder.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. If you are logged into the NYU network [you can read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK QUESTIONS: Contribute at least 1 question below.

### Questions | [Examples](Example-Questions)
* your question, your name
* Are there references or guides to help you work in the RGB color system?, Eva Philips

### Add Your Homework
* Boaty McBoatface -- [blog post](url to blog), [zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews) -- any other comments
* NAME -- [my blog](http://blank), [my sketch](http://blank)
* Eva Philips -- [Since I have some coding background, I am really excited to dive deeper into computing and to learn new languages.  These new languages will allow me to develop more creative projects that hopefully integrate the physical and computing world.  I also have noticed how powerful and informative interactive mappings and graphics can become.  I would love to use p5.js to develop data driven maps or graphics that convey a message or teach something to the user.  It would be especially appealing to use interactive mapping/graphics in a way that addresses an important cause or issue that faces the world today.  The most pressing issue that would be interesting would be to find ways to express the gravity of climate change and the things we can do to make a positive difference for our environment. 

Along these lines, I envision the projects that I make this term to fall under these categories: combining physical objects with computing and interactive mappings/graphics.  A few months ago, the New York Times created what became a popular graphic entitled An Extremely Detailed Map of the 2016 Election.  I found this project to be extremely interesting and informative.  I spent hours searching and zooming around this map to understand my own district as well as districts in places I have never been.  This map provides a wonderful user experience while informing the user in extreme detail.  While I understood why the political map of the United States is shifted red due to the vast difference in populations of states, it wasn't until I explored this map that I truly felt like I grasped the population disparity and how that impacts elections. Seeing all of this information in this way provides an understanding of the information that really could not be grasped before seeing this map.  Developing maps and experiences like this one would be a wonderful way to explore my new computational skills this term.  Since I am a mechanical engineer, I am also interested in potentially combining my physical computing class with this one to see what types of physical projects I could develop and enhance with my computing knowledge.] (https://www.evaphilips.com/intro-to-computational-media/2018/9/5/week-1-how-computation-applies-to-my-interests), [For my Week 1 drawing sketch I developed an elephant out of triangle elements.  Elephants are my favorite animal and the mascot of Tufts University, where I got my undergraduate degree.  I also wear an elephant necklace almost everyday.  

Once I decided to make an elephant for my sketch I completed a quick google search for elephant sketches.  In my search I was inspired by this image of an elephant sketched out of triangles and other basic shapes (Figure 1).
  Figure 1 : Inspiration sketch 
Figure 1: Inspiration sketch

I sketched out my own version of this elephant, simplifying the shape in a way that I could recreate in p5 (Figure 2).
  Figure 2 : Paper sketch/map 
Figure 2: Paper sketch/map

As you can see from Figure 2, I first labeled each triangle with a distinct number. Then, starting from #1, I mapped out each triangle into my p5 sketch.  Along the way, I recorded the coordinates of each vertex so that I could easily connect the triangles as I went.  In order to stay consistent and not mix up the coordinates, I started with the vertex on the bottom most point of each triangle and then worked my way clockwise.  This way the mapping of each triangle was the same for any adjustments I made later. The coordinates were more or less guessed based on the way I drew my initial paper drawing.  Eventually I ended up with a p5 sketch that resembled my original drawing (Figure 3).
  Figure 3 : Initial p5 line sketch 
Figure 3: Initial p5 line sketch

Once this was complete, I played around with color and fill() to incorporate some depth into the image.  I also removed the stroke lines to enhance the final image.  My process is shown in the video below (Figure 4).

Figure 4: Process

The final product is shown in the image below…
  Figure 5 : Final Product 
Figure 5: Final Product

Overall, I am pleased with how this sketch came out and the method I developed to execute it.  My system of recording the coordinates sped up this process quite a bit.  I also think that the method of sketching without a fill initially was an efficient use of time.  In the beginning I was planning to use rectangles and ellipses in addition to triangles in order to add more complexity to the image.  Once I began coding, however, I noticed that we do not have the tools yet to rotate shapes so triangles seemed like the best shape to implement.  I could manipulate the vertices of the triangles using the triangle() function without needing to know how to rotate the triangle.  I think my lack of computational knowledge here taught me a great coding lesson.  In coding, there is never one way to do something.  In this case my lack of the rotation commands forced me to find a new way to get a similar outcome.  I imagine I will come across this type of problem a lot as I continue this term in computational media. My code is made mostly of changing the fill color,  drawing a triangle and repeating.  I see how the repetition could be solved and shortened with the use of conditional statements that we will learn later in the semester.  I also could see how an algorithm might be able to be developed in order to choose the coordinates of the vertices instead of using a guessing system.  While developing this sketch, I found the addition of color to be the most difficult of this process.  There are so many combinations of colors to choose from and finding an assortment that I liked for this sketch took some time.  There were some instances where I was attempting to get a general shade of one color and ended up with a completely different color.  I am definitely going to need to practice using the RGB color system.  Using the p5 editor for this project was generally enjoyable, I don't have any complaints about it yet.] (https://www.evaphilips.com/intro-to-computational-media/2018/9/5/week-1-elephant-drawing), [](https://editor.p5js.org/evapphilips/sketches/SkbhCBhvm)