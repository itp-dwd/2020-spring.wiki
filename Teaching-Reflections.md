## Week 1:
* Students seem generally excited about being evaluated with "Grades" / scores according to our grading rubric. Given the limited time, this is one way to resolve the issue that students often don't get enough feedback for their work.
* 2.5 hours goes by quickly. I was hoping to do some more discussion on the HTML Guide and maybe even talk about the CSS guide as well, but by the time we finished the Studio part of Week 1, we have 15 min left of which I took the remaining time to discuss the Assignment #1. 
* I would've liked to walk through more of the syllabus since there's so much information there, maybe next time instead of slides, better to walk through the syllabus? Otherwise assign reading the syllabus as part of the assignment.
* The students asked a lot of good questions. 
* I felt I was a bit all over the place when going through the Code of Conduct. I didn't explain policy on cheating, but I did mention that there are ways to report behavior that is unbecoming of an ITP student.
* I needed to be clearer about why in this session we were using the Github desktop tool to "push" our changes up ==> the reason being that SSH key setup takes some time.
* The studio glosses over details about commandline/terminal commands. It wasn't good to just say "type these commands". So we ended up spending more time talking about some of those commands. They seemed to like the "magic" of being able to send commands to their machines via the terminal. 
* The visual design of thigns like OhMyZsh and Iterm seemed to trip students up - just ensuring them that what I had vs what they had was the same was an important note.
* After the class I received this question:

```txt
 would like to ask you what the recommended workflow is when working with Terminal, VS Code, and Glitch to create a webpage.

For example, (Let me guess)

1. In VS Code, open an index.html and write code.
2. In the Terminal, run "python -m SimpleHTTPServer" to create a local HTTP server.
3. In the Browser, visit http://localhost:8000/ to see the result.
4. Repeat steps 1 and 3 until I have a satisfying result.
5. If I think I made a meaningful change, In the Terminal, run "git add . && git commit -m "changed something" && git push" (Is it okay to use "git push" instead of using Github Desktop?)
6. Repeat steps 4 and 5 until I finish my project.
7. When I'm finished and ready to share my work, In Glitch, click "Import from Github".

OR, can I also

1. Code directly in Glitch while seeing the result in real-time.
2. If I think I made a meaningful change, In Glitch, click "Export to Github". (This seems to create a branch called "glitch" in my repo)
3. When I'm finished, go to my Github repo, then click "Compare & pull request" and then click Merge pull request. (Maybe this step is not even necessary if we keep the branch separately?)

I just accidentally found the second workflow while asking this question but it seems it is more convenient since I can do everything in Glitch in a real-time manner.

So my questions would be, 
1) which workflow do you suggest most? Is my second workflow okay?
2) how often should we commit the changes? Is there any general rule of thumb for this?

Thank you so much in advance!

```

To which I responded:

```txt
I would almost always go for a unidirectional workflow as you’ve pointed out in the first option:

For example, (Let me guess)

1. In VS Code, open an index.html and write code.
2. In the Terminal, run "python -m SimpleHTTPServer" to create a local HTTP server.
3. In the Browser, visit http://localhost:8000/ to see the result.
4. Repeat steps 1 and 3 until I have a satisfying result.
5. If I think I made a meaningful change, In the Terminal, run "git add . && git commit -m "changed something" && git push" (Is it okay to use "git push" instead of using Github Desktop?)
6. Repeat steps 4 and 5 until I finish my project.
7. When I'm finished and ready to share my work, In Glitch, click "Import from Github”.

This is because Glitch is one of the only platforms-as-a-service that provides a live coding environment. Everything else like Heroku or AWS or digital ocean do not offer this functionality. An analogy to coding directly to glitch would be similar to doing your code editing directly via a FTP client to your server which is almost never the best practice.

Another way to think about it is that your git tracking is your source of truth. Everything you commit is vetted by you and annotated. When you push those changes to your remote Github Repo, what you’re saying is: “hey, these are ready to be integrated and deployed onto the server” . IMHO I think it is good to press the “deploy” button so that you’re sure those changes you’ve applied are what you want the world to see. 

In summary:
Unidirectional workflow: always develop locally, track using git, then push changes up to github/glitch.

Hope this helps! 
```

In summary:
* I think we could have spent more time on the studio as a mechanism to walk through the important takeaways from the class which were:
   - intro to the commandline
   - intro to vs code
   - writing html code
   - what is git and the git process / the git mantra
   - pushing to remote
   - connecting github to glitch

If I were to do this again, I would
* keep:
   - the details about logistics
   - the short intro to the internet
* shorten:
   - introductions
* spend more time on:
   - the studio
   - what is git and how it works
   - the workflow / unidirectional workflow / git as a source of truth
   - HTML syntax and vocabulary
***
* I think that the studio was successful, it seemed like everyone was working together and answering each other's questions to get the whole thing to work. 
* I don't think I spend enough time on git and command line, I glossed over a lot of the commands. Luckily we'll use these tools every class so there will be tons of time to ask more questions. That being said, I don't think it's important to fully understand these tools upfront, so I would have liked to spend a little more time thinking about what the essential things to know about these tools are. 
* I had a hard time remembering where information was. Like I was trying to find a image that explained git commits, and it was in the week 1 document, but not the slides or the git guide. In the future, I think we should just make sure the slides match what's in the week documents. 
* We're trusting them to learn a lot of stuff on their own in this class. Just something to keep in mind!
* I also didn't get to talk about HTML or CSS at all, so I'm super curious to see what their projects end up looking like. 
* We got into a fun meta discussion about using software to make software, and about how certain software tools only have a command line interface.
