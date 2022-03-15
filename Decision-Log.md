# 🗝️ Motivation

This table tracks the key decisions I have made over the course of this project. The problem is stated, then potential solutions to the problem are justified. I choose one solution. Finally, during sprint retrospectives, I reflect on each decision (where relevant).

# ⚔️ Decision log

## 🔆 Front-end JS framework

Decision | Motivation | Pros/cons | Solution | Reflection
--- | --- | --- | --- | --- |
_18/06/2021_<br/><br/>Which front-end JavaScript framework? | Most web development teams in industry use some kind of JavaScript framework. | Vue is very accessible, and I am new to JavaScript frameworks. It has plenty of clear documentation. I am comfortable with Vue due to my work in TechLauncher, but there is still a lot I have to learn about the framework.<br/><br/>React.js is very popular. Its popularity means that it also has good documentation. Xero uses React.js to build their application. I am not as comfortable with React.js as I am with Vue; this means that I will need to prioritise learning React.js over building my application. | I have chosen Vue.<br/><br/>The goal of this project is more holistic than learning any single technology. The experience of learning more of Vue will be translatable to other frameworks, such as React.js. | **14/02/2022**<br>I'm returning to this project over 6 months after I started it. For this reason, Vue.js was a great choice. I became very comfortable with Vue through my work in TechLauncher, so returning to it hasn't required any significant revision on my part.<br><br>**15/03/2022**<br>Vue is still working great for me. The only issue is that Vue doesn't seem built for accessibility. Specifically when building an SPA. I don't know if any frameworks have any significant edge over Vue in this department though?

## 🔆 Story point estimation

Decision | Motivation | Pros/cons | Solution | Reflection
--- | --- | --- | --- | --- |
_18/06/2021_<br/><br/>Which kind of story point estimation should I use? | Estimating user stories is a key process in Agile. In TechLauncher, my team used a modified Fibonacci sequence to estimate stories and found it unrelatable. | I am used to the modified Fibonacci sequence. It appears more professional than other kinds of story points, which may increase confidence. However, the modified Fibonacci sequence is uninspiring (it's just numbers). This lack of inspiration has previously made the process of estimating user stories less authoritative.<br/><br/>T-shirt sizes are more inspiring than the modified Fibonacci sequence. This is because they map to a physical object, and thus feel more tactile. This is also because they are less dry than the modified Fibonacci sequence. However, I am not used to t-shirt sizes, and so I may find it difficult to work with t-shirt sizes while estimating. | I have chosen t-shirt sizes.<br/><br/>The argument against the modified Fibonacci sequence is not totally compelling. But I believe there is little harm experimenting with t-shirt sizes. If they work better for me, I will better understand my tastes. | **14/02/2022**<br>T-shirt sizes was an adequate choice. Returning to this project after a long break, it's pretty intuitive to see which stories are bigger than others.

## 🔆 Iteration length

Decision | Motivation | Pros/cons | Solution | Reflection
--- | --- | --- | --- | --- |
_18/06/2021_<br/><br/>How long should my iterations be? | Iterations are a core process of Agile. The length of the iteration affects motivation and the effectiveness of time estimation. | 2 weeks is industry standard. Therefore, I would be emulating the approach that most Agile teams take. However, I already gained experience with 2 week iterations during TechLauncher. Additionally, 2 week iterations are designed for Agile teams, not individuals following Agile processes; therefore, it may not be enough time to complete anything substantial.<br/><br/>3 weeks gives me more time to implement user stories than 2 weeks. This may feel less pressuring, and therefore allow me to produce better work. However, I don't believe that I will be motivated by a 3 week timescale; I believe there will be a dip in my motivation in the middle of the iteration. | I have chosen 2 weeks.<br/><br/>2 weeks may not be enough time to complete any of my user stories. But I don't have enough experience with Agile to know for sure. However, I am sure that 2 weeks will be much more motivating and interesting than 3 weeks. | **14/02/2022**<br>I don't think I was originally working on this project for long enough to finish an iteration. But returning to it now, it doesn't seem like the best decision. 2 weeks feels a bit short given I have study, family, and hobbies to attend to. I'll stick with 2 weeks for now though and see how I go -- there's zero risk in doing so.<br><br>**24/02/2022**<br>Having an iteration length at all feels arbitrary. I'm not tracking velocity because I don't need time estimation. Therefore, iteration lengths are unnecessary. I won't be enforcing this going forward.<br><br>**15/03/2022**<br>The decision to discard iteration lengths was a good one. I didn't need to focus-switch to Agile processes once during Iteration 2.

## 🔆 SPA or MPA?

Decision | Motivation | Pros/cons | Solution | Reflection
--- | --- | --- | --- | --- |
_14/02/2022_<br/><br/>Should I make a single-page application (SPA) or multiple-page application (MPA)? | An SPA is a site that dynamically and selectively rewrites the body of an HTML document with data from a server. An MPA is a site that replaces the HTML document entirely with data from a server. The answer to this question affects aesthetics and efficiency. | An SPA has the potential to be more aesthetically pleasing, as it circumvents the MPA's occasionally clumsy method of loading new server data. This method can be replaced with more appealing transitions. An SPA has potential performance benefits after the initial page load. I have never created an SPA -- it would be a good learning experience.<br><br>An MPA is easier to implement (it's the 'default'). It can be faster than an SPA with poor caching. An SPA can be difficult to optimise for SEO and link preview if implemented in a certain way. | I'm going to make an SPA.<br><br>This project is mainly for learning. I've always wanted to make an SPA. The choice is pretty obvious. Given my unwillingness to dive too deep into any technology, I won't be solving the SEO, link preview, and caching issues in the MVP. | **15/03/2022**<br>The decision to build an SPA has caused unforeseen accessibility issues that have no perfect solutions. However, learning about this has expanded my understanding of a11y. Learning about SPAs in general has been fun too.

_**Sources**_

* https://en.wikipedia.org/wiki/Single-page_application
* https://stackoverflow.blog/2021/12/28/what-i-wish-i-had-known-about-single-page-applications/

## 🔆 Automated unit testing in the MVP or no?

Problem | Motivation | Pros/cons | Decision | Reflection
--- | --- | --- | --- | --- |
_15/03/2022_<br/><br/>Should I make more automated unit tests? | The testing techniques I use informs code quality and robustness. It also informs development efficiency and robustness. | Automated unit testing is a positive step towards code quality, robustness, and development efficiency. However, because I'm not very experienced with testing Vue applications, it significantly blocks the development of the rest of the project.<br><br>Lower code quality and robustness. Potentially lower development efficiency. However, I get to spend more time on the rest of the project. | I have decided to not make more automated unit tests.<br><br>Although automated unit testing is ideal and is something I want to learn about, I believe that because it such a blocker, it should be out of scope for the project. I am very interested in exploring automated unit testing with JS frameworks though. This could be something I explore in a later release. |

## 🔆 Template

Problem | Motivation | Pros/cons | Decision | Reflection
--- | --- | --- | --- | --- |
_dd/mm/yyyy_<br/><br/>Question | | | |