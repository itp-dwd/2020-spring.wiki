# Q&A: Questions from the homework

# From Assignment #1, Section 1

## Q: **"I definitely generated ssh key but still had to use GitHub Desktop to push the changes to my existing repository. That makes me think I still don’t get the procedure ‘git add . — git commit  -m '  right. More precisely, I feel a little lost when I start thinking what is doing what at the certain point — Terminal, editor, GitHub? Could we talk through the ‘ideal process’ of developing page one more time in class?**
  - A: There is no "ideal" process - everyone kind of comes up with a process and system that works for them. However, in this class we are sticking to this "unidirectional work flow" as shown in this video on [DWD: Web Development process with Git](https://youtu.be/L_r5ta5Kdjk). 
  - Needs clarification: Did you add your SSH keys to Github? There's 3 steps: [1. Generating the SSH keys](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent), [2. Adding the SSH keys to Github](https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) and last, [3. Adding the remote URL of your github repo to your local repository](https://help.github.com/en/github/using-git/adding-a-remote)

##  Q: **Since I also take UX/UI class I was wondering how Sketch designers deal with CSS? Do they have to keep something related to it in mind while prototyping?**
  - A: There are many different philosophies on the coupling between design and development. In some ways, it can be good for design and development to be separate so that web designers can think up wonderful layouts, styles, and interactions without constraints and let their imaginations push forward aesthetic possibilities. On the other hand it is also really important to be able to realistically translate designs into a layout in development. There are plug-ins to sketch that will translate your designs to CSS rules and vice versa(e.g. https://github.com/JohnCoates/CSSketch) but there are no hard and fast rules or solutions. Depending on where you work, sometimes you'll get designs landing on your desk and your job is to translate them to code. In other environments you'll be intimately involved with the design specifications. As your skills mature, you'll be able to get designs and translate them to code fluidly but this takes practice and experience! So practice practice practice! 

## Q: **I've deleted so many versions of the READMe.md file and can't figure out how to push it into gitHub locally!!!! HALP!**
  - A: When you send something to github you are doign `git push` if you are trying to sync you local repository with your remote github repo, you are going to do `git pull`. 

## Q: **I had a question about how to use offsets on the animations with grid elements. For example, if I made a class with an animation which changes position between time 0% and time 100%, I want to control the offset for the start of the animation with the ID property of the same DIV in the grid.**
  - Needs clarification: Are we talking about an element in CSS grid (i.e. the layout functionality) or your self-defined grid? 
  - You should only have ONE unique ID per page. If you have multiple elements with the same ID, then the element that was last named with that ID will be the one selected. 

## Q: **Will localhost still be necessary if I already finished the development process? What will happen if I don't do localhost before I enter git command lines. Because I have to stop terminal or open a new terminal window to enter git command lines.**
  - A: Let's separate our processes here:
  
  | process | how | what it does | what you can do |
  | :---    | ---  | ---  | --- |
  | local web server    | terminal window #1: `python -m SimpleHTTPServer`  | creates a local web server to emulate what it would be like for a web server to serve up your files   | You can develop locally and see you changes at: `localhost:8000` |
  | version control with git   |  terminal window #2: `git add .`, `git commit -m "updates file"`  | tracks files in a version control system specific to your project. Every single new project you make will be a separate git repository  | use git as a way to version control your projects and aids in devOps processes like deployments to servers etc. |
  | editing and updating code    | in your text editor like VS Code  | changes your website or application  | see those changes in your web browser by refreshing your page if your local web server is running  |

## Q: **I'd really like to go over the process for developing the website and SSH keys again. I struggled more with setting up the site than I did with creating the content.**
  - A: You'll find that this is actually a common experience and one that even experienced developers struggle with which is that: DevOps -- the development operations -- which includes deploying, local development processes, etc can be hard and confusing and actually take up more time and creates more problems than actually building your work. This is why there are specifically DevOps engineers who work on these types of things! However, this is not an excuse from the fact that you'll need to develop the base level skills to be able to navigate these needs on your own while as you mature as a developer. 
  - Please see: [the answer to this question above](#q-%22i-definitely-generated-ssh-key-but-still-had-to-use-github-desktop-to-push-the-changes-to-my-existing-repository-that-makes-me-think-i-still-dont-get-the-procedure-git-add---git-commit--m--right-more-precisely-i-feel-a-little-lost-when-i-start-thinking-what-is-doing-what-at-the-certain-point--terminal-editor-github-could-we-talk-through-the-ideal-process-of-developing-page-one-more-time-in-class)

## Q: Also, how can I make the background color for my `<ul>` to encompass the bullet points.

  - A: Adding list items to a any list whether it is an ordered list (`<ol></ol>`) or unordered list (`<ul></ul>`) looks like this:

HTML:
```html
<ul>
 <li>item 1<li>
 <li>item 2<li>
</ul>
```

To change the background of that block you'd do:

CSS
```css
ul{
  background-color: tomato;
}
```

Notice how the unordered list becomes the **parent** of the list items and therefore the background will be shared across all the list items.


## Q: **I get the sense that there are lots of things to explore (especially in CSS) that I haven't even glanced at because I haven't thought of them as options. Are there any good resources anyone could recommend to challenge me to do things in HTML/CSS that would lead me figure it out on my own?**
  - A: Oh yes! There are tons of resources:
  - The best CSS course I ever took was: https://www.udemy.com/course/advanced-css-and-sass/ ==> This is the most comprehensive foundational course on layouts and CSS best practices I know of. 
  - Games can be fun:
    - Flexbox froggy: https://flexboxfroggy.com/ 
    - CSS Diner: https://flukeout.github.io/ 
  - On a more self-directed note, the best learning experience for me is to take a website: e.g. The New York Times or Are.na homepage and try to recreate it on your own. Going through the process of reverse engineering other sites is the best way to start identifyign all the nitty gritty details that make sites look and feel the way that they do. It will also give you clues into the ways that other designers and developers structure their thinking and designs!
  
## Q: How can we add images to a website directly from our computers/not using an image source link?
  - A: It is important to think of web apps and web sites as self-contained entities. Once you deploy your project online, ONLY the things living within your project folder will be the things that are online. Therefore, in order to link to files or images in a web project, those files need to be WITHIN your project folder. Ideally in a folder called `assets` or `images`. If you want to add an image or asset to your project, you can use a *relative* path URL to that file from your `index.html`. This means that if your project directory looks like this:
      
```txt
 /myCoolProject
   index.html
   /assets
       t-rex.png
```

- Then in your `index.html` your `img` tag will look like: `<img src="./assets/t-rex.png"/>`

- If your project directory looked like this:

```txt
 /myCoolProject
   index.html
   /assets
     /images  
       t-rex.png
 ```
- Then in your `index.html` your `img` tag will look like: `<img src="./assets/images/t-rex.png"/>`

## Q: **What is the difference between a CSS id and class?**
  - A: The difference between CSS `id` and `class` are their level of **specificity**. You can think if and `id` as being unique -- there should only be ONE unique `id` per page (e.g app, login-button). Ids are unique identifiers and therefore, you only want to apply them to items on the page if they require unique attention. CSS `class` is a more general way of classifying and grouping elements. Let's say you have a web page with 2 lists. On one list you have a list of dinosaurs and on another list you have a list of doughnut flavors. Let's also say you want all of the `font-size`, `color`, and `line-height` for BOTH lists to be the same BUT you want the `background-color` to be different between the two lists. You *could* write the same CSS rules for BOTH lists over and over again, but this is unnecessary if you "class" them in a useful way. You could apply `<ul class="cool-list bg-green"></ul>` for the dinosaur list and `<ul class="cool-list bg-pink"></ul>` for the doughnut flavor list. The classname `cool-list` would be used to define the styles for `font-size`, `color`, and `line-height` and the `bg-pink` and `bg-green` would be separately used to ONLY define `background-color` style. This allows you to selectively apply CSS in generic and flexible ways. What is tricky is there are are no hard and fast rules about this, so following conventions like the [BEM](http://getbem.com/introduction/) convention for CSS can help you structure your thoughts.
        - A: See: [The difference between CSS id and class](https://css-tricks.com/the-difference-between-id-and-class/)

## Q: **On the second page of my A1 website there is an empty box at the bottom with a red border. I know it has something to do with CSS styling, but why is it there?"**

There is likely a CSS style rule you've applied somewhere that is being added to that DOM element. The best way to debug this is to search where in your CSS there are rules defining a `border: 1px solid red` or even looking for RGB colors or HEX color definitions to track down where those styles are coming from. You can also use the [DevTools] to interactively select that "problem" item to see where those styles are coming from. 

## Q: **Why when I add sound successfully in the local host, but not playing the sound in glitch?**
  - A: This has to do with your file path to your `.mp3` file. Looking at your project -- https://henrywang95-dwd.glitch.me/Assignment1/loading.mp3 -- in your `index.html` file you'll want to change the file path to your audio mp3 from `/loading.mp3` to `./loading.mp3`. The reason for this is that your `baseURL` for your glitch project is pointing to `https://henrywang95-dwd.glitch.me`. If you do not put the dot `.` before the slash `/` in your file path, your file won't point to the correct place relative to the directory that the file is in.

## Q: **After clicking an answer, the next question appears in the middle of the screen. I could do this by adding `<a name="question3"></a><br /><br /><br /><br /><br />` before the actual question in order to place it in the middle. Although this worked, I wonder if there is a better way to make the question(anchor) appear in the middle.**

* short answer: We will cover this with Flexbox. 
* On a more meta note: HTML should just be for your content and not define presentational  aspects of your site. Therefore using HTML breaks like `<br>` or any other kinds of HTML tags that affect the presentation of your content are not recommended because you can achieve all this with careful application of CSS coupled with well structured HTML. As your skills develop, you will be able to completely separate your concerns between HTML content and the layout/style/presentation with CSS.

## Q: **I want to know more about how engineers' work flow about design the website, how do they deal with different components in the same layer?**
  - A: Need for clarification: If we're talking about how a *developer* would structure HTML to effectively apply CSS so that elements in the same block are placed according to a defined grid, this is one question. If we're talking about how a *designer* would handle components of a web *design* file this is another question. I think you're referring to the former question (how to effectively layout a page) ==> we will get to this, this week (week 2)!

## A: Ahh, I have thousands of files in my git tracking for some reason, what is going on??? 

It looks like you’ve created a git repository within your Users directory which you should not do! Basically what this means is that you’ve added ALL of your files from your entire machine into git tracking. 

This is likely caused by doing “git init” in your terminal BEFORE you `cd` into the project directory like `first-website` . What you’re seeing is the entirety of your machine being tracked on git because of this.


I would ask you do to the following:
1. navigate to: /Users/joeyklee
2. open your folder in the Finder
3. make sure that you can see your Mac's hidden files https://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/  
4. you’ll see a folder called “.git” - this is what is causing all of your issues. Likely you’ll have create a git repo out of your User’s directory ==> delete that folder. 

Next time you do “git init” make sure you have changed directories to your project folder FIRST.

# From Assignment #1, Section 2

## Q: **How do you implement animation with just HTML and CSS, no JS?**
- A: Using [CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations)! They are a type of keyframe animation—you define the state at a few different points, and then define an action to trigger that animation. CSS has [pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes) that are often used to trigger animations, e.g. start an animation when you hover over an element.

## Q: **How do you create multiple pages on a website and link to them? I'm stuck on one page.**
- A: By creating multiple HTML files, and then using `<a>` tags to link to them. For example, say you have an `index.html` that looks like this:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>My Homepage</title>
</head>
<body>
  <h1>Welcome to my site</h1>
  <a href="about.html">About</a>
</body>
</html>
```

which renders to

<img width="543" alt="Screen Shot 2020-02-03 at 11 33 16 AM" src="https://user-images.githubusercontent.com/6063380/73671488-06f61880-4679-11ea-8ff0-6c2a1fcff02d.png">

you'll need to create a file in the same folder called `about.html`. When you click on the link "About" on `index.html`, you'll notice that the url changes to http://localhost:8000/about.html.

One important thing to keep in mind is that you'll need to include any CSS/JS/images/etc. you need in `about.html`!

## Q: **How do I position stuff on the screen without using exact pixel measurements?**
- A: Because digital screens come in many different sizes, often positioning is done using percentages or `vh`/`vw`, or elements are responsive using [flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) or [grid](https://css-tricks.com/snippets/css/a-guide-to-flexbox/). We'll talk more about this in week 2. 

## Q: **Why are we using git from the command line and setting up ssh keys when we can use GitHub Desktop?**
- A: For a few reasons.
  1. In practice, `git` is most commonly used from the command line.
  2. GitHub is *one* place to host code. There are other sites, like GitLab and BitBucket, that don't have a tool like GitHub Desktop.
  3. When you're trying to figure out how to do something with git (e.g. how do I delete a commit?), if you search on the Internet, you will get back command line results.
  4. It will help you understand git better. You will be powerful!

## Q: **I think I really messed up my git history. How do I start over?**
- A: In your project folder, there's a hidden folder called `.git`, which contains all of your git history (the commits, branches, etc.). You can delete it, and your project will no longer be tracked by git, unless you run `git init` again. You can delete this folder by doing the following:
1. Navigate to your project folder in the Terminal.
2. Run `open .`, which opens the folder in Finder.
3. We need to reveal hidden folders, which you can do by hitting `Command` + `Shift` + `.`. A grayed-out folder called `.git` should appear.
4. Drag this to your Trash.
**NOTE**: It is possible to delete this folder from the Terminal; however, it's a very dangerous command that we are not yet ready to learn. If you know what this command is, be extremely careful!!

## Q: **I'm really having a hard time with git. Help?**
- A: There's a Coding Train Series called [Git For Poets](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV). Watch it! Also, IMO, git is the hardest tool we'll use in this class. Also, with git you can usually undo anything.

## Q: **I want to do ___. Do I need to use JavaScript? How do I know if I need to use JavaScript?**
- A: There's no hard and fast rule here. There are some things you can do either in CSS or JS. If you need to change the DOM (the HTML), you will need JS. If you want to do something based on events not covered in CSS pseudo-classes, you'll need JS. If you want to use any browser API (Canvas, Web Audio, File, Geolocation, Acceleration), you need JS.

## Q: **I struggled this week with the design? How do I work on this?**
-A: Week 2, we'll talk about design process. 

***
***
***

# From Assignment #2, Section 1

## How can I add a border to just one side of a box in CSS?

HTML:

```html
<div class="box box--border-left"> Hello there lovely person</div>
```

CSS:
```css
.box{
	width:auto;
	height: 2rem;
}

.box--border-right{
	border-left: 1px solid black;
	border-right: none;
	border-top: none;
	border-bottom: none;
}
```

## Is it better to use the script inside html or in a separate file? What's the difference? Thanks!

Best practice is to use define your JS in a separate `.js` file. Writing in the `<script>` tags is helpful for quick prototypes or purposefully for keeping all your code in one place. 

You almost always will want to separate the files out for better maintenance and code separation. 

## I am still unable to push the code into Github. If you get some time, can you please help me? "Can we go over responsive layouts and @media again?

Let's do this during office hours please. If you cannot make the allotted times, please book a separate time via email. Thank you! 

## I think I'm still unsure how to actually translate the grid of a visual design to HTML/CSS... How do you remove a white border around div elements?"

By default, elements will not have a border. Quite likely you've defined somewhere in your CSS a definition for white border. 

## Are there any best practices to customise Visual studio code editor, so that the syntax was more visible? I have it all highlighted but somehow my eyes are getting really tired. 

You can customize the colors that you want for you code editor. 

Go to:

1. File -> Preferences -> Colour Theme

You can see additional notes here: https://medium.com/datadriveninvestor/making-your-code-editor-feel-like-home-customizing-vs-code-b858d4938cb


## And also is there anything like 'tidy code' command in p5 web editor? To make the messy code neater instantly. 

Yes! This is also a great practice for keeping your code tidy and readable. 

To do this in VS Code:

1. press: `shift` + `cmd` + `p` to open up your "command palette". 
2. type: `format document`
3. press: enter
4. you can select how you'd like to format your code.

If this does not work you may need to install a code formatter in VS code which you can do by going to the "extensions" and installing a code formatter extension. Common code formatters are: "Prettier"

## I had an easier time setting this up this time around but I still got really confused after I created my git repo from my terminal and it wouldn't show up on Github. Could we perhaps go over it again? 

Your error has to do with the fact that you’ve not set a “remote” url for your repository on Github. 

With git projects, you create a local git project and you still need to create a New Repo on Github the website. Then you connect your local GitHub repo to the remote repository. 

See: https://www.toolsqa.com/git/local-repository-remote-repository/ 



## Also starting the layout got confusing as well and I was wondering if we could go over that again as well.

The first place to start is to break down the smallest elements or units in your layout. The columns are a great place to start. Can you identify 3 columns? 4 columns? 8 columns? Reverse engineering a layout is about finding the patterns in someone else's design and starting to articulate them. 

It is helpful in this case to also start with Typography as well. What are the font sizes you're seeing? Can you start to see where the type breaks onto another line? Could those be hints to where your columns and rows start and begin?

It takes time to start to develop and eye for this, but it all comes down to practice!

## what are best practices for nesting divs?

There are no hard and fast rules. However you can think of everything as parent-children and sibling-sibling relationships. 

If you are showcasing a list of elements, then probably using a `<ul>` or `<ol>` with nested `<li>` elements makes sense. 

If you have three featured images you want to highlight in your `<header>` you can think about including a parent `<div>` with three children `<img>` divs to contain them as a cohesive unit. 

It all depends on your content structure. The more you examine other people's HTML code, explore CSS libraries like [Bootstrap](https://getbootstrap.com/) or [Materialize](https://materializecss.com/) or [Tachyons](https://tachyons.io/components/), you'll start to see some patterns emerging!

## I have so many! Why do my js functions work in the index.html and not the main.js document? Also, how can I get my header texts to be responsive without compromising the aesthetic?

You have to make sure your `main.js` file is linked in your `index.html`. If it is not included as a script, then it will not run. 

e.g.

HTML: `index.html`
```html
<body>
  <script src="main.js"></script>
</body>
```

JS: `main.js`
```js
console.log("hello");

```

## Are there faster ways to adjusts CSS code?

The "easiest" way is to use the devTools for the most responsive feedback. However, you still need to adjust the code in your CSS files. 

It may seem tedious now, but you will get faster with practice! 

## Is there a way to easily make text vertically align with the div it is in? I used "line-height" to do this but I want to know if there's a simpler way.

There are a number of methods, however one way to do it would be to use a flex container on your text:

HTML:
```html
<div class="poem">
  <p class="poem__content">Roses are red, violets are blue</p>
</div>
```

CSS:

```css
.poem{
  height: 4rem;
  border: 1px solid black;
  display:flex;
  justify-content:center; /*this will align your text vertically in the container*/
}
.poem__content{
  font-size: 1rem;
}
```

***
***
***

# From Assignment #2, Section 2

## Q: **What is plagiarism in the context of writing code? Can I copy and paste code I found on the Internet?**
- A: It is totally fine to copy and paste code into your projects, as long as you credit it. When you write code, you don't have to reinvent the wheel every time. In fact, putting together different pieces of code is a significant chunk of what we do when we write software. You don't need to fully understand every piece of code you use!

## Q: **Do we need to create a repo for each assignment? How do I stay organized?**
- A: Yes, you need to create a repo for each assignment. I recommend organizing yourself on your computer like this:
```
dwd/
  A1/
  A2/
  A3/
```
Then, each assignment folder is a _separate git repository_, i.e. you run `git init` in each one separately. And each one is connected to a separate repo on GitHub.

## Q: **These assignments are big and I'm confused about expectations!**
- A: The assignments are really big! Our expectation is not for you to understand everything, or do everything perfectly. Each of these assignments _could_ be worked on for a while. It's more important to us that you try, that you document the things that you struggled with, and that you understand the bigger pieces involved, such as the workflow from local -> github -> glitch. Focus on getting _something_ working rather than making sure you've done all of the pieces of the assignment. 
- See also [Time Commitment and Outcomes](https://github.com/itp-dwd/2020-spring/issues/71)

## Q: **Let's talk more about layout.**
- A: I will talk about this in class! Here are some flexbox resources:
- One important thing: Flexbox is for TWO DIMENSIONS. It can be used for 3D/Grid layouts, but it's harder.
- [Flexbox tutorial](https://internetingishard.com/html-and-css/flexbox/)
- [Flexbox Froggy](https://flexboxfroggy.com/)

## Q: **Let's talk about @media tags.**
- A: Sure. Here are some resources too:
- [Responsive Design](https://internetingishard.com/html-and-css/responsive-design/)

***
***
***

# From Assignment #3, Section 1

## Q: How to add the degree symbol (°) to the weather temperature?
- A: You can either:
  * Use the HTML entity:
    ```html
    &#176;
    ```
  * OR just use the "emoji" character (however the HTML entity is recommended)
    ```txt
    °
    ```
## Q: Working with font-size, re: responsive web apps.

- A: Aside from the layout, adjusting font-size is probably the style that will require the most adjustment. The short answer here is that in your designs, you will define type hierarchies for your different screen sizes and adjust them all accordingly. 


## Q: 1) I am a little confused using double quotes (")  vs single quotes (') vs. backticks (`) in code. Double quotes " " are more or less clear but I see people using the last two interchangeably. What's the best practice to use all of them? 

- A: The best practice AFAIK:
  - For normal **strings**:
    - generally it is better to use double quotes "" since this is the way valid JSON is written
    - single quotes work fine
  - **Template Strings**:
    - The backticks are used to create **template strings** which allow you to intermix javascript into a string e.g.:
    ```js
    const name = "joey"
    const greeting = `hello, my name is ${name.toUpperCase()}`
    console.log(greeting) // hello, my name is JOEY
    ```
  

## Q: 2) A little bit of CSS — I've been told about the plugin Perfect pixel for Chrome, is it worth exploring (at least for this class)? 

- A: Any tools you find are worth trying and exploring. Most of the time there are no hard and fast rules. If it helps you, then go for it. 

## Q: "Is there a difference between the older way of declaring a function and declaring it as an arrow function, and could that be affecting the speed at which the function is called?

- A: Yes, there is a difference between the old way of declaring a function and the new ES6 arrow function.   
  - Flavio Copes the concept of scoping in arrow functions which is one of the main aspects: https://flaviocopes.com/javascript-arrow-functions/ 
  - The speed should not be affected by the style of function declaration. Quite likely what you're experience is a network call (e.g. `fetch()`) request that is sending back a lot of data or the server you're requesting from is very slow or being bogged down by lots of requests. 


## Q: How do you actively create CSS styles with JS? is it better to change a whole CSS class/id or should instead change the parameter with JS? 

- A: I would use javascript to dynamically apply and remove css class definitions rather than affecting the style directly in the DOM element. This is where good BEM practices also come in handy.

  in `index.html`
  ```html
  <style>
  .header__cta{
    width: 50%;
    height: 4rem;
  }
  .header__cta--bg-blue{
    background-color:blue;
  }
  .header__cta--bg-red{
    background-color:red;
  }

  .header__cta--border-green{
    border: 2px solid green;
  }
  </style>

  <header class="header">
    <h1 class="header__title">Hello World</h1>
    <button class="header__cta header__cta--bg-blue">learn more</button>
    <button class="header__cta header__cta--bg-red">get started</button>
  </header> 

  <script>
    document.querySelectorAll(".header__cta").forEach(item => {
      item.addEventListener('click', (event) => {
          event.target.classList.add.('header__cta--border-green')        
      })
    })
  </script>
  ```

## How can you save parts fo the JSON file in case you exceed the requests for the API? 

- A: You have a few options:
  - You save those requests to a file if you know you're going to want to have the results of many 
  - You can use a **promise loop**: https://www.taniarascia.com/promise-all-with-async-await/ where you can loop through a bunch of promises
  - Our this is where having your own server is helpful so that you can pass your client side requests through your own custom server to handle the bulk API requests. 

## Q: Are most pages made of just one html page and everything is loaded on there? Much more, but to tired to ask right now. I'll write in the blog after some coffee (:

- A: Single Page Web Applications will usually have 1 HTML file whereby JavaScript is used to update all the contents of the page - see: https://flaviocopes.com/single-page-application/. Single Page web applications using frameworks will handle client-side routing in different ways depending on the framework you're using. Hash Routing vs. History Routing are the two ways routing is handled which speak to the idea of different "pages" or locations on your site. 
- A: it is perfectly fine to have multiple HTML pages e.g. `index.html`, `about.html`, `contact.html`, however you can start to run into maintenance issues if you copying code from one page to another. For smaller projects this is totally fine!

## Q: "Can you style input boxes separately from input text? I ran into problems when trying to make a transparent input box with the text at full opacity.

- A: see below:

```html
<style>
  *{
    box-sizing:border-box;
  }
 .form__input--text{
  /* these affect the text in the input */
  color: tomato;
  font-size: 20px;
  /* these affect the box itself */
  border: 2px solid black;
  box-shadow: 2px 2px 4px black;
  background-color: white;
}
</style>

<form>
  <input class="form__input form__input--text" type="text" value="hello world">
</form>
```

## Q: Sometimes the latency between a requesting information from an API and displaying the response is really high. What are some strategies to ensure that users won't think the website is broken if they don't see immediate feedback?"

- A: You can use a loading wheel to indicate that something is loading: https://www.w3schools.com/howto/howto_css_loader.asp 
- To implement this, you can think of the process like:
  1. The user makes a network request ==> show the loading wheel
  2. when the request is fulfilled ==> remove the loading wheel.

## Q: I tried to use appendchild to add a img in one div, but some how I can't change the position of the new image, is there any way to adjust it?

- A: Remember that `appendChild()` will place the child element in the order that it is received. You can define CSS classes for how your element should be styled, and when you create your element, you can add the css class to it.

```html
<style>
.card{
  display:flex;
  flex-direction:row;
}
.card__img{
  width: 50%;
  height:auto;
}
</style>

<ul class="cards">
</ul>

<script>
// select the cards list
const cards = document.querySelector('.cards');

// create a new card
const newCard = document.createElement("li")
newCard.classList.add('card');

// create an image
const cardImg = document.createElement("img")
cardImg.classList.add('card__img');
cardImg.src = "https://dog.ceo/api/breeds/image/random" 
// create some text
const cardText = document.createElement("p")
cardText.textContent = "Who's the dog that loves to plaaaaayyyyyyy";

// append the items to the new card
newCard.appendChild(cardImg, cardText)
// append the card
cards.appendChild(newCard);
</script>

```

## Q: How to properly make the flexbox responsive to the page resize?

- A: This has to do with your media query. Make sure:
  1. your media queries either come AFTER you default style definition OR at the bottom of your CSS. 
  2. Ensure that your screen size is actually able to go to the size definition you specified. Sometimes some browsers won't go smaller than ~500px. 
  3. Ensure that your media query is valid. Test it in a controlled setting like a separate HTML file to see if you can get the behavior you want. 
# From Assignment #3, Section 2

## Q: Just learned about VSCode deleting all of Simone's files and I'm scared of this happening. How can I prevent this?
- A: You can totally disable git integration in VSCode. Go to Code -> Preferences -> Settings, then search "git.enabled" under User settings, and set it to "false". 
If you notice that git is tracking a lot of files you don't mean to, then you likely ran `git init` in the wrong folder. You can fix this by figuring out the folder you did run it in (like your home directory `~`) and moving the `.git/` folder in there to the Trash.

## Q: How do you use `debug` breakpoints?
- A: Here's a [tutorial](https://developers.google.com/web/tools/chrome-devtools/javascript) about using the Chrome Developer Tools to debug JS. The process is very similar in Firefox.
There's also a [Dev Tools guide](https://github.com/itp-dwd/2020-spring/blob/master/guides/dev-tools.md) in the class curriculum!

## Q: I'm having a hard time reading API documentation. How do I get better at this?
- A: For me, the best tools are (1) `console.log`, (2) `debug`/breakpoints, (3) [Postman](https://www.postman.com/), (4) time/experience, and (5) trial and error. The documentation is never perfect and makes a lot of assumptions, and I find the best thing to do is to just debug everything until you get what you want. 

## Q: How to properly setup API keys/OAuth?
- A: To protect your API keys, you'll need to make API requests from Node. We'll talk about how to do this in Week 4. You'll store your keys in a JSON file, and then not commit that file to git by using a `.gitignore` file.

***
***
***

# From Assignment #4, section #1 (joey's section)


## Q: About gits. Why there is a git:(master) line in the example screenshots, but I can't see it in my terminal window?

* A: I use a program called "oh my zsh" to help make my terminal a bit more handy: https://ohmyz.sh/ 
* A: Additionally I use a program called iTerm2 that allows for more handy things like split terminal windows and saving workspaces.

## Q: How to put rainbows in terminal?

* A: 

## Q: Does this service do the job of the postman? — https://www.codepunker.com/tools/http-requests

* A: yes they do basically the same thing. I'd stick /w Postman if possible however. 

## Q: Is it a bad idea to change a username on GitHub, will it destroy some of my links, etc.?"

* A: short answer, yes it has the potential to cause some headaches, but better to change earlier than later if you are thinking of changing usernames.

## Q: How do I use Postman? For what? How do I connect my front end with my server side? How does this whole process tie together? Could we do an overview of this week and last week put together? (APIs) Are there any other examples we could look like to understand?


## Q: When i pushed my project to glitch, glitch will not load the p5 canvas for the project. Wondering how can I fix this problem 



## Q: Just a suggestion. It would be great if you could slow down and help us revise whatever we have done so far. 


## Q: Can an API deal with other types of data formats other than json?


## Q: Can we review how app.get formats our get requests?


## Q: Even if I update my package.json file to recogninze that server.js is now in the server folder, it will not work. 


## Q: Need some clarification on how to populate html with the things we're generating with node.


## Q: In practical terms, at least in this example, what is the use of a PUT request in addition to a POST?

## Q: Ok so now my data can be accessed...How can I keep my data in MY server on MY computer without having to upload it? How can I filter users, requests, etc beyond an access key?

## Q: Still don't understande very well how to implement the authentication tokens into the requests. I know it has to do with the header but honestly I could no grasp in the time we had. I'm sure I'll have it down by next week.


## Q: Can we please review fs? specifically how to reference a file that's in a different sub folder?

## Q: Can we please review the formatting of GET requests?

## Q: Is there a template we can use for API documentation?


# From Assignment #3 and #4, Cassie's Section
## Q: How do you keep secret variables (API Keys, MongoDB URL)?
* A: Using a `.env` file and the npm library `dotenv`. On Glitch, you then add a `.env` file to your project.

## Q: How can I assign database ids in alphabetical or chronological order?
* A: IDs are not intended to be used that way. Instead, you add `createdAt` and `updatedAt` fields to your Document to generate a timestamp. You can let Mongoose add this automatically by adding `{timestamps: true}` to your Mongoose Schema (see [timestamps documentation](https://mongoosejs.com/docs/guide.html#timestamps)).

## Q: What is `event.preventDefault()`?
* A: For many events on HTML elements, there is a default behavior. For example, the default behavior when a users clicks on `<a href="https://neopets.com" onclick="handleClick(event)" target="_blank">Go to Neopets</a>` would be to open Neopets in a new tab. However, if you added an onclick handler to this element: 
```js
function handleClick(event) {
   event.preventDefault();
}
```
Then the tab would not open.

## Q: I'm confused about the folder structure.
* A: See [Boilerplate Express App Structure](https://github.com/itp-dwd/2020-spring/blob/master/guides/project-development-checklist.md#boilerplate-express-app-scaffold).


# From Assignment #5, section #1 (joey's section)

## Q: I would also note, just in case, that not all of the files could be added to my GitHub repo (nodes_modules) and, for some reason, to glitch (package-lock.json). However, I didn't have a lot to actually deploy this week on glitch at all. "

## Q: I am getting the same message "We're sorry, something went wrong! Please try again, or try refreshing the editor." From glitch in the past two weeks, wonder what would cause this and how I can fix it? Is it because Glitch prefers one web application and I have 5? 


## Q: What is the difference between a project and a cluster in MongoDB?


## Q: Mainly what other types of databases can we use, what it means to use a relational vs non relational. I also have a lot of questions about video-streaming and networked devices!

## Q: Did our proposal need to be a github document? Hoping not, but happy to redo if necessary!

## Q: I am still in two minds but I either would like to work on the weather API and rewrite the animation part myself or continue working on the Todo app and add more features like  option to add attachments and deadline. I will keep you posted once I start work on this.


## Q: Can I choose between NeDB and Mongo for the Final Project? It's not clear.