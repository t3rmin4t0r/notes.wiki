# Programming Languages Don't Matter to Programmers

This is true. I have found myself productive in a new programming language in about 2 days of tutorials and some over-the-shoulder help by someone who knows the the language.

But this applies to programmers, not to projects. And this was a harsh lesson in reality for me, multiple times over the last 10 years or so.

Here are a bunch of hard lessons from my experience, which should probably serve as an answer to anyone who again asks me "Why not clojure or scala?" [[1]](https://twitter.com/ScriptDevil/status/384351939065966592),[[2]](https://twitter.com/vijay750/status/380344856725299200) & [[3]](https://twitter.com/ananthmv/status/380343376375054337).

I don't care about the tool when I'm working on something for fun. In fact, occasionally I go out of my way to use the wrong tool. But more often than not, I pick a tool which will maximize my productivity while minimizing the time I spend debugging after I write it.

The critical factor is often zero to first unexpected issue. The faster I hit an issue in my thinking, the better I like the language - the more time I spend figuring out the details of the language to do something the less I like it.

But here come the exceptions.

As a professional engineer, I choose my languages with slightly different criteria than my personal comfort and immediate productivity.

There are some things I really care about as a paid developer & software architect.

* Stability
* Agility
* Staffing
* Deployment
* Productivity

They don't always align up, but that's sort of my priority order. 

### Stability
I would rather work in a language that doesn't throw up surprises during implementation which is sort of what stability stands for here - than a language that has/will bite me badly two weeks into a project.

Ruby-On-Rails is a classic example of something which has done this to me. Updated gems tended to break code all over the place.

### Agility
Agility is often very valued, but it is a double-edged sword as well. It really strikes close to heart during the first iteration of an idea. Radically rewiring an app half-way through is a tough ask anyway, but some languages particularly dynamic ones make it very difficult to know if you got it right in a hurry. The trouble is not that you refactored, but that the error will come up sometime during runtime instead of during a routine rebuild of the code - in fact, some of the code will run until you hit a method you renamed or added an arg. Then *BOOM*, restart the edit-update-cycle again.

Javascript + inheritance belongs firmly in this territory. Very agile to write, but impossible to rewrite parts in a hurry.

### Staffing
Staffing is a bigger issue in language choice than productivity. Now this does not figure in most programmers' head, but when you get given the role of an architect it becomes a blinking warning. If I can't find someone who can take up one of my projects when it enters the bug-fix/maintenance mode, then I will be pulled out of everything else I'm doing to fix production issues. 

This is where Scala failed me and badly. I wrote a peep-hole based optimizer/profile for Flash in Zynga. This was entirely written in Scala and hooked into a web interface with PHP + Gearman. Basically all you had to do was do change your `swf_location` to `.../zprof-inject.php?url=.../Game.swf` and voila you got a profile enabled flash binary. This was something that would unpack the original Swf (debug symbols included) with [apparat](https://github.com/joa/apparat) and inject in calls to a profiler class, include the Profiler.swc as code block in the swf and ship it back.

It worked awesomely, the Scala code enabled me to process multiple `ActionscriptByteCode` blocks in thread pools without any change. But the problem came up when I had to hand it out to someone else to maintain, when I started working on something else. 

The code was too clever, it was too complex and mostly I needed a Scala programmer to take over. But I was the only who had written any Scala in the team. It ended up dying a very slow death merely because it did not meet the right person to work on. 

And I learnt that cool code dies a quick death. Well, part of it was my fault, because I didn't want to babysit it either - I was all out of gum and taking names.

### Deployment
A lot of developers do not think for a moment about deployment. And that is how you end up with systems which need to be broken down into bits and reassembled for upgrades. But more importantly, there's a lot of hell to go through when you start deploying some strange platform into production. It could be something as simple as a version conflict, mixed with a lot of dependencies which looks like a grocery shopping list.

My favourite target here is python2.6 and RHEL5. Well, I agree that 2.6 totally makes sense for anything. But the first person to add it to the system has a large challenge ahead of them - I had to rebuild every python extension into a python26-<extension> to avoid conflicts and also put in ABI version checks in. 

Well, eventually we did use python2.6, but that took about 2 weeks out of the timeline to build RPMs/deps and all the other framework bits required for `multiprocessing` and `asyncore` to work well. It was worth the effort, but it was something we did before we put hard-deps on 2.6.

There are other bits that similarly bit me as well, like multiple installs of the same package, so that "deploy and activate" are 2 steps with the possibility of an easy rollback. I spent a lot of time working it out and ended up a way to make the problem go away - [yum-multiverse](https://github.com/t3rmin4t0r/yum-multiverse)

This is where I'm starting to like ideas like [docker.io](http://docker.io/). All they have to win me over is a neat way to flatten out images afterwards, so that I'm not in _It's AuFS all the way down!_ fs perf issues.

### Productivity
For most people, this is the first criteria for a language choice. But if the language fails any of the criteria above, it will eventually destroy the productivity advantages it brings. A very productive language that is hard to deploy or hard to find people with skills will eventually kill the project or worse, make it a one-man-project. 

I hate one-man-projects for one reason. I like my time off. I want to disappear up a mountain with a tent or be half-way across the state on two wheels. The last thing I want is for someone to call me up and cancel my leave. Or end every vacation with a crowd of people waiting to grab you and make you work 70 hour weeks fixing everything that broke while you were away.

I don't think I have ever picked out an unproductive language. But occasionally, you end up picking a hard way to do things because productivity is not a daily measure - a lot of it is picking the right tool that gets the job done  well.

## Conclusion
In this context, I would say that I have broken these rules many times over. 

Sometimes it has been a mistake, sometimes it has been revolutionary.

And there's only one way to find out - always be ready to throw away the first version :)