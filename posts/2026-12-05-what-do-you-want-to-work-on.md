---
title: "What do you want to work on?"
date: "2026-12-05"
author: "Sivana Hamer"
excerpt: "A non-simple answer to what I want to work on after my PhD"
---

Being a PhD student is not forever, which is a good thing if you had a terrible PhD and a sad thing if you had a wonderful PhD. 
Given that I am closer to finishing my PhD than starting, I keep getting asked, "What do you want to do after?" or alternatives like “When are you graduating?”.
I have been asked this question almost every day this past month, including, funnily enough, during a routine doctor's checkup unrelated to my PhD. 
Still, I do not have a simple answer to that question.
I recently came across [a blog by another student](https://simran-khanuja.github.io/blog/what-do-you-work-on/) explaining what they wanted to do after their PhD. 
The post resonated with me and inspired me to write my own answer. 
For me, though, my answer starts with my *why*.

People start their PhD with different whys that carry them through the good and bad days, as my advisor Laurie Williams says. 
The why you want to do a PhD is deeply personal and really only needs to make sense to you. 
**In my case, I want to become a world-class researcher and continue conducting research in my career, as I truly love research.** 
I am still on my way to defining what I fully mean by a world-class researcher, which was obviously more of a career goal than a specific PhD goal. 
Still, I am having a wonderful PhD that has exceeded all my expectations and is shaping me towards that path.

Peeling back through [Ikigai](https://en.wikipedia.org/wiki/Ikigai), what I want to do is work on fascinating software problems, solve hard problems that matter to software practice, use scientific methods to provide evidence-based solutions, and have fun while doing research.

## What do I like? Working on fascinating software problems

While for thousands of years researchers have been fascinated by the stars, cures for disease, and the meaning of life, I am fascinated by more recent software problems that arise from technology.
The problem that has fascinated me and ties together my work is software measurement, as it has implications throughout practice and research. 
Practitioners use measurement to understand the current state and improve. 
Meanwhile, research uses software measures to build theories to analyze, explain, predict, and guide action in software development[^1].

Defining “good” software measures is an open, hard problem that has eluded definitive solutions, and our current measures have systematic errors. 
Software vulnerabilities are used as a proxy for quantifying software security, even though not all vulnerabilities are reachable, exploitable, severe, or relevant in all contexts.
Lines of code are used as a proxy for code size, even though the counting rules are not standardized and are programming language dependent. 
During my PhD, I have been working on defining measures for software security to help mitigate compromises, while during my master's I worked on defining software contributions as an alternative to software size. 

While the software measures adopted were never perfect, the proxies have eroded further in value given the widespread use of LLMs in software engineering. 
What do vulnerabilities reveal about software security, given that they can be found cheaply and at scale? 
Why should we care about lines of code, given that software development is moving towards abstracting away from code implementation and size? 

Measures cannot be built in a vacuum. 
Software measures need to be practical to adopt and to work across organizations, domains, ecosystems, and over time. Systems need to be developed to automatically quantify the measures. 
Research must also advance to incorporate evolved software measures. 
Through my PhD work, I am developing ecosystem-agnostic compromise measures, building technology for measures, and incorporating the measures into solutions to secure the software supply chain.

Software measurement has been a fascinating, deeply intellectually stimulating problem I have been working on. 
I see this problem as a rare and exciting opportunity to contribute to and shape foundational measurements, as ubiquitous as the metric system in physical systems. 
**While what I want to work on in the future does not need to be only about software measurement, the software problems must be fascinating to me.**

## What does the world need? Solving hard problems that matter for software practice

Software problems that are not hard do not currently fascinate me, since what drew me to research was the intellectual challenge. 
In my master's program, I found a hard problem I believed was important. 
But I struggled to connect software contribution measurement to who should care and why it truly matters, given my solution-first approach. 
Meanwhile, during my PhD, I began working on software supply chain security, an area that was of current interest in software practice. 
Learning from my master's, I decided to adopt a problem-first approach, identifying hard software security problems and then focusing on relevant solutions in software measurement. 
I have realized that solving hard practitioner problems that people care about is one of my greatest motivations and joys as a researcher. 

It is difficult to find hard, important problems alone. 
My advisors, Laurie Williams and William Enck, have encouraged me to work with practitioners in my PhD. 
I have also had other mentors, such as Bob Callaway, Justin Cappos, and Santiago Torres-Arias, who have opened opportunities and shaped my vision of what it means to collaborate with industry. 
I have also had collaborators (too many to count) who have been extremely kind, patient, and knowledgeable, and who have pushed my research to be way more useful. 
I believe this interaction with practice is why my work has gained attention from industry and government in podcasts, press releases, and invited talks. 
Throughout my PhD, I have also grown to really enjoy working in systems security, as it is a domain with many hard, important problems for practice.

To find these types of problems, it is important to focus on understanding the core research problems faced by practice rather than on solving what practitioners believe are their problems. 
It is similar to requirements engineering in software, where people ask for one thing, but if you deliver exactly what is stated, you might, more often than not, provide a solution that does not really solve the underlying problem. 
Although understanding the underlying problems is non-trivial and requires considerable time and effort, in some cases, research arises from that understanding. 
Furthermore, interactions with practice need to be mutually beneficial, as practitioners are human beings, not experimental subjects[^2], and you need to have a giving mindset. 
Still, hard and important problems make publishing even harder, but I have found solace in knowing that hard research matters and is difficult to duplicate. 

Many software problems exist, but software problems that enthrall me are hard, important problems for software practice. 
The highlights of my PhD have been when my solutions have helped practitioners. 
**I want to work on solving hard, important problems, with a near-term focus on the software supply chain security measurement, given that there is still much to be done.**

## What am I good at? Using scientific methods to provide evidence-based solutions

As someone considered quite hard-working, if I am interested and persistent, I can become good at most things[^3]. 
But my major focus has been honing my skills in computer science research for the last few years. 
In particular, I have been primarily involved in empirical software engineering research, grounded in the use of evidence to answer research questions. 
For example, in our [ICSE 2026 paper](https://dl.acm.org/doi/full/10.1145/3744916.3773194), to answer the question of “how can we stop major software supply chain compromises,” we systematically synthesized what happened in the compromises and mitigations to provide an evidence-based answer.

Given the prevalence of imposter syndrome in academia, it is hard for anyone to truly feel they are good at something. 
Objectively, I have published in multiple top-tier software engineering venues, received multiple prestigious awards, and gotten strong interest in my research from practice, so I must be doing something right? 
I am not particular about which empirical method I use and have varied widely between quantitative and qualitative approaches and have focused on using the most appropriate method given the problem. 
I am extremely systematic in solving problems, care deeply about mitigating biases in research, and like to adopt non-standard research methods, as I am prone to working on non-standard problems. 

Something I have noticed is that I have also evolved my work to go beyond characterizing problems to actually provide solutions. 
While knowing that problems exist is important and is what much empirical software engineering work focuses on, I believe that the only way we can make the world a better place is to actually solve them. 
That is something I am enjoying, as it provides a more solution-oriented mindset in systems security, which my more recent work has focused on. 
I do not feel particularly attached to focusing on a single technique, such as static analysis or fuzzing, given that, as with empirical research, the methods I wish to learn and employ will derive from the problem being solved. 
Also, mastering and combining both empirical methods and systems security techniques seems complementary and will produce even stronger research. 
I am also extremely interested in learning other approaches to science, to better answer research questions.

While science is under pressure as LLMs shift research burdens and expectations, the scientific process provides incredible and unique benefits to society. 
How we conduct science might evolve, but I want to play a role in shaping and preserving what is good. **I want to continue using science to provide systematic, evidence-based methods to help practice solve problems.**

## What can be rewarded? Having fun while doing research

Traditionally, Ikigai ends with “What can you be paid for?”, but alternatively, the question can be “What can be rewarded?”. 
Research has been deeply rewarding for me personally and professionally. 
Personally, I have grown in so many unexpected ways. 
Presenting in front of world experts is definitely nerve-racking, and something I did not think I would do, but getting through it is so exciting. 
Even more so when you get people to care about what you are doing or solve an actual problem they are facing. 
Seeing how I am continuously improving in my craft is incredibly motivating, as I want to know how far I can go. 
Motivating students who are earlier in their journey is incredibly satisfying for me, and it is really amazing to see how I have inspired others. 
Professionally, it has led to fulfilling work that I hope will become a long-term career. 
I have also met amazing collaborators who inspired what I do and motivated me further. 
I feel like I am making a difference by helping make the world a better place through my research.

Yet if I had to summarize[^4], I have been having a lot of fun. 
What has made my PhD especially fun is the community. 
I have wonderful advisors who truly care about me and my success and are incredible role models. 
My labmates have also been a continued source of inspiration and support that I did not know I truly needed. 
I also have fun hanging out most days, and my lab has such an open environment as we celebrate others' wins and support people through the bad days. 
I have also had so many fantastic collaborators and mentors, even outside my lab, who have just made research such a joy. 
I have met so many people who will be lifelong friends (including my advisors, cough). 
I honestly have very few truly bad days because it is a lot of fun just being around people who push me to grow and care. 

Research has many rewards. 
For me, it is just a lot of fun to be in an environment where people actually care about others and push everyone to become better. 
Since research can be such a competitive and lonely environment, making it fun for everyone improves the experience. 
**While what I want to do in the future may evolve, I will not give up on making research fun for me and others.**

## TL;DR: So… what do you want to work on? 

What I want to work on after my PhD needs to align with the work I want to pursue, so I can offer my best to the world as I do want to be a world-class researcher.
Still, as the qualities I am looking for are specific, I want to find the right position.
Given everything, I currently believe the best fit would be a tenure-track faculty position or as a research scientist in industry. 
I do know there are other, rarer positions in industry and government that might also fit with what I want. 
As is the case for everyone, what I want to work on will evolve as I gain more experience and knowledge in my career. 
But, this post provides an answer for now and at minimum a reply for my next routine doctor's visit.

[^1]: The chapter by Sjøberg et al. about “Building theories in software engineering” in *Guide to advanced empirical software engineering* is a great read about theory building in software engineering.  
[^2]: Depending on your research design, they are experimental subjects. But if you do software research, they are also who you are helping, so be kind and work with them.  
[^3]: Maybe not dancing. I am really bad.
[^4]: Which does not come easily to me. As Reviewer 2 tells me, my writing is “excessively narrative”. Others, including myself, agree.