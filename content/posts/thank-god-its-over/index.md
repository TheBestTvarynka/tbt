+++
title = "Thank God it's over"
date = 2026-11-29
draft = false
template = "post.html"
description = "todo"

[taxonomies]
tags = ["ai", "thoughts"]

[extra]
keywords = "AI"
toc = true
# thumbnail = "dgg3-thumbnail.png"
+++

# Disclaimer

This post is not as informative as my other posts.
**To be honest, this is my first emotional post.**
I will talk about AI, what I think about it, my impressions (mostly about the positive sides), and my emotions.
So, if you are looking to improve your AI workflow, you are in the wrong place.

# Intro

Wow, you are still here? :flushed:

LLMs have significancy improved over the last year.
Two years ago I was skeptical about AI-driven development.
They hallucinated a lot; they produced a questionable results.
Of course, it was possible to achieve something using LLMs.
But for me, it was often easier to implement a thing myself.

2026 changed a lot.
I am finally comfortable working with LLMs and like AI-driven development.
For someone, it is like a blessing.
For someone, it is like a curse.
Many devs love a new power.
Many devs have lost the joy in programming.
There are a lot of sides to this gem.
I will try to describe how I see it.
I bet I would love to reread this post in a year or two :wink:.

# Goodbye manual reverse engineering

Surprised I started from this one?
I was never a professional reverse engineer.
But I always worked in system-programming and needed to reverse engineer a thing or two time to time.
I used [WinDbg TTD](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/time-travel-debugging-overview), [IDA](https://hex-rays.com/ida-pro), and bunch of other analysis tools for reverse engineers.
I felt extreme joy when I found the root cause of the crash, or when I finally understood why the bug was happening.
But looking back, I can confidently say I don't want to repeat this experience.
It was a lot of manual labor.
Trying any idea took a lot of time and effort.

Almost two months ago, Microsoft has announced WinDbg MCP: [Introducing WinDbg MCP: Debug with natural language, grounded in evidence](https://devblogs.microsoft.com/performance-diagnostics/introducing-windbg-mcp-debug-with-natural-language-grounded-in-evidence/).
Thankfully, I had a suitable task that involved crash analysis and a bit of reverse engineering.
And I tried it.

It worked perfectly :star_struck:.
The agent reverse engineered the Windows built-in Smart Card Minidriver and YubiKey Smart Card Minidriver behaviours in almost no time!
It found the root cause of the RDP scard logon and fixed it.
It took me a day to do the job that took me months in 2024 :exploding_head: (I wrote about it in 2024: [Windows smart card cache](/posts/win-scard-cache/) and [Smart card container name](/posts/scard-container-name/)).
It was such a relief.

{% note_info_block() %}
**Thank God manual reverse engineering is over.**
{% end %}

Out of pure curiosity, I asked the Claude agent to extract Kerberos encryption session keys.
I knew it is possible because a custom Kerberos implementation was used and for some period of time, encryption keys are present unencrypted in memory.
The agent refused to do that :roll_eyes: :

{{ img(src="no-no-no.png" class="ci b1")}}

I explained many times that it is a custom library with source code available, and I want to just log encryption keys if I want.
I couldn't convince him.
Claude accepted the task only when I lowered the model from Opus 5.5 to Opus 4.8.

{{ img(src="kerberos-encryption-key.png" class="ci b1")}}

I still do not quite understand Anthropic's reasoning behind that: they do not allow to do the task using Opus but allow using Haiku.
I can do the same task with less-capable module but with more of my own effort.
So, what is the difference?
Time to get it done?
I suppose that's the best they can do to stop people from using their models to do malicious things.

I hope local LLMs will succeed :grin:.

# Now I dream more

In 2025 I designed and implemented multi-device data synchronization for Dataans (my note-taking app): [Announcing Dataans v.0.3.0](/posts/dataans-0-3/).
That year I spent a lot of time exploring the synchronization approaches, pros and cons, designing the architecture, and finally implementing.
I was very cautious and thoughtful about every next step.
I knew that every wrong step will cost me days of work.
As the result, I spent around half of the year (reminder: this is a pet project I work on in my free time) and around 10k LoC: [github/TheBestTvarynka/Dataans/pull/98](https://github.com/TheBestTvarynka/Dataans/pull/98).

Today I would land this feature a lot faster.
Do not get me wrong.
I am not talking about 1-3 days.
I am talking about a few weeks.

I would still need to do a research but today AI searches information faster and better then me.
I only validate findings.
I would still need to design the architecture and today AI can point me to common disadvantages at the start.
I would still need to try a PoC (proof of concept) and AI can land me a PoC in almost no time.
Even more, today I can have a few PoCs, try them all, and select a better one.
Not theoretically better but practically.

{% note_info_block() %}
**Thank God manual code typing is over.**
{% end %}

Currently, I have a big todo list of things I plan to add to the Dataans app.
Today I do not need to select only the most important ones because I know I can implement them.
I know that almost everything I want will be landed in from 1 to 4 evenings.

AI allows me to have big plans on my personal projects.
_And I think it's beautiful._
In other words, [AI Made Me Braver](https://neilkakkar.com/ai-made-me-braver.html) (recommend reading this post. I agree with every sentence in it).

Many devs do not use the application they develop but only imagine how the user feel.
Developing the project you actually use teaches you a lot about Software Engineering.
When you use the tool you develop, you start better understanding the product side of SE.
I am a Project Manager and Product Owner of my personal projects.
And as Project Manager and Product Owner, I love AI :upside_down_face:.

# Find another joy

Many developers lost their joy of programming since AI-driven development become a mainstream.
I felt that too but I found an another joy.
And you can too (or you have already found).

Many devs loved typing the code.
I loved it too.
Typing always brought me calm and a sense of control over the codebase.
Typing was a form of thinking for me.
Since AI writing all the code, I needed to changed my way of thinking.
Now I spent more time (more then ever) designing the feature, exploring corner cases, investigating use cases, and overall planning so AI could implement it without making major decisions on its own (except trivial ones).

For me, the most loved thing about programming is thinking.
Before AI-boom I have been thinking about _"How to implement it?"_.
Now I think _"How to make sure that it works as intended"_ and _"How to keep it manageable"_.
I shifted my way of thinking, but the job did not get less interesting.

SE is not solved.
You are still needed to design features, keep the project secure, evaluate risks, and blah-blah-blah.
At this point, your main task as an engineer is to make sure that the project does not have security holes, will be stable and manageable in the future, and is not going to chaos.
The SE industry does not have proper solutions but it makes the situation even more interesting.

Some teams completely discarded code reviews.
Some teams still do it.
Some devs say that you still need to understand every bit of the codebase.
Some devs say that you do not need a complete understanding, just ask AI about the project's architecture.
We do not have right answers and only future will show us how it will turn out.
I am thrilled to see the future of the SE industry.

# Final thought

{% important_info_block() %}
**The best thing I can do (and you too) is to learn new tools, try more new technics, and not lose the head in all this neuro-slop :zany_face:.**
{% end %}
