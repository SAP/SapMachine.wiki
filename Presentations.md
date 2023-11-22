Our team gives many presentations at conferences and meetups all over Europe and elsewhere.
We collect these here.

Johannes Bechberger ([blog](https://mostlynerdless.de))
--------------------------

Johannes Bechberger is a JVM developer working on profilers and their underlying technology in the SapMachine team at SAP. This includes improvements to async-profiler and its ecosystem, a website to view the different JFR event types, and improvements to the FirefoxProfiler, making it usable in the Java world. He started at SAP in 2022 after two years of research studies at the KIT in Java security analyses. His work today comprises many open-source contributions and his blog, where he writes regularly on in-depth profiling and debugging topics and works on his JEP Candidate 435 to add a new profiling API to the OpenJDK.

Since 2023 he's touring the Java User Groups and conferences of Europe, like JavaZone and Devoxx Belgium to speak on various topics.

_All of the following talks are his._

Unleash the power of Open-Source Java Profilers
-------
_Alternative titles: Profiler Tools for Java | Your Java Application Is Slow? Check Out These Open-Source Profilers_

Profilers help to analyze performance bottlenecks of your application –  if you know which to use and how to work with them.

There are many open-source profilers, like async-profiler or JMC. This talk will give you insights into these tools, focusing on understanding the basic concepts of profiling like flame graphs and more, the usage of async-profiler and JMC, and the advantages and disadvantages of the different tools.

The talk will end with personal insights into my profiler development and a successful profiling workflow that resulted from this.
https://speakerdeck.com/parttimenerd/unleash-the-power-of-open-source-java-profilers

_[Collection of reading material](https://mostlynerdless.de/profiling-talks/)_

[![Slides](https://mostlynerdless.de/files/blog/231122-082951.png)](https://speakerdeck.com/parttimenerd/unleash-the-power-of-open-source-java-profilers)

[![JavaZone Recording](https://mostlynerdless.de/files/blog/231122-082512.png)](https://vimeo.com/861946709)

Date    | Event    |  Location   | Links
--------|----------|-------------|--------
Nov 21 - 23, 2023 | [JCon World](https://2023.world.jcon.one/) | Online | [Schedule](https://sched.co/1RRZ7)
Oct 18 - 19, 2023 | [Basel One](https://baselone.ch/one) | Basel, Switzerland | [Schedule](https://baselone.ch/speech.html?id=771854C5-8D91-4397-8F2D-BDC421D3CD61)
Sep 12, 2023 | [JavaForum Nord](https://javaforumnord.de/2023/programm/) | Hannover, Germany |
Sep 6 - 7, 2023 | [JavaZone](https://2023.javazone.no) | Oslo, Norway | [Schedule](https://2023.javazone.no/program/d69ca0c0-fbce-4a36-8f92-21b39456c0bd), [Recording](https://vimeo.com/861946709), [Slides](https://speakerdeck.com/parttimenerd/unleash-the-power-of-open-source-java-profilers)
Jun 14, 2023 | [Karlsruher Entwicklertag](https://entwicklertag.de/) | Karlsruhe, Germany |
Jun 7, 2023 | [JDriven Full Stack Conference](https://jdriven.com/full-stack-conference-2023) | Nieuwegen, Netherlands |
May 31, 2023 | [JUG Milano](http://www.jugmilano.it/meeting-145.html) | Milan, Italy | [Schedule](http://www.jugmilano.it/meeting-145.html), [Recording](https://www.youtube.com/watch?time_continue=350&v=DhYDzff6UCE)
Mar 27 - 29, 2023 | [QCon London](https://qconlondon.com/recap/mar2023) | London, UK | [Schedule](https://qconlondon.com/presentation/mar2023/your-java-application-slow-check-out-these-open-source-profilers), [Recording](https://www.infoq.com/presentations/profilers-open-source)
Oct 18, 2022 | [JUG Karlsruhe](https://jug-karlsruhe.de) | Karlsruhe, Germany | [Schedule](https://jug-karlsruhe.de/content/java-profiling-tools/), [Recording](https://www.youtube.com/watch?v=Fglxqjcq4h0)


Writing a Java Profiler in Pure Java
------
_Alternative title: Write your own Java Profiler in 240 lines of pure Java_

Profilers help to analyze performance bottlenecks of your application if you know how to use them. Getting to grips with profilers helps to understand how they work: Profilers aren't rocket science. A usable Java profiler can be written in 240 lines of pure Java code, allowing you to fix performance issues and add custom features quickly.

This talk will give the fundamentals of Java profiling and how Java profilers typically work, followed by a detailed explanation of how to develop a functioning profiler in a few lines of Java code. This talk will also explain how you can use it in production to analyze performance issues and show briefly how to work with a widely used open-source profiler based on the same principles.

_[Collection of reading material](https://mostlynerdless.de/profiling-talks/)_

Do you trust profilers? I once did too
------------

Profilers are great tools in your toolbox, like debuggers, when solving problems with your Java application. I'll tell you some of their problems and a technique to cope with them in this talk.

There are many open-source profilers, most notably JFR/JMC, and async-profiler, that help you to find and fix performance problems. But they are just software themself, interwoven with a reasonably large project, the OpenJDK (or OpenJ9, for that matter), and thus suffer from the same problems as the typical problems of application they are used to profile.

_[Related blog post](https://mostlynerdless.de/blog/2023/02/20/do-you-trust-profilers-i-once-did-too/)_

[![Recording from GPN 2023](https://mostlynerdless.de/files/blog/231122-092449.png)](https://www.youtube.com/watch?v=6DbjSN-nCcY)

[![Slides](https://mostlynerdless.de/files/blog/231122-093430.png)](https://speakerdeck.com/parttimenerd/do-you-trust-profilers-i-once-did-too)



Date    | Event    |  Location   | Links
--------|----------|-------------|--------
Jun 8 - 11, 2023 | Gulaschprogrammiernacht | Karlsruhe, Germany | [Schedule](https://cfp.gulas.ch/gpn21/talk/VFBQ88/), [Slides](https://speakerdeck.com/parttimenerd/do-you-trust-profilers-i-once-did-too), [Recording](https://www.youtube.com/watch?v=6DbjSN-nCcY)


Instrument to Remove: Using Java agents for fun and profit
-------
I'll present you with all the techniques to write a Java agent and javassist based instrumentation code to find unused classes and dependencies in your project. Knowing which classes and dependencies are not used in your application can save you from considering the bugs and problems in these dependencies and classes if you remove them, helping to guard against supply chain attacks.

Java agents and instrumentation of a few lines of code can save you a lot of effort and implementing them is great fun :)

_Reading material: [Instrumenting Java Code to Find and Handle Unused Classes](https://mostlynerdless.de/blog/2023/04/06/instrumenting-java-code-to-find-and-handle-unused-classes/) and [Class Loader Hierarchies](https://mostlynerdless.de/blog/2023/06/02/class-loader-hierarchies/)_

[![Recording from GPN 2023](https://mostlynerdless.de/files/blog/231122-091823.png)](https://www.youtube.com/watch?v=3cjDdXTKe1M)

[![Slides](https://mostlynerdless.de/files/blog/231122-090651.png)](https://speakerdeck.com/parttimenerd/instrument-to-remove-using-java-agents-for-fun-and-profit)

Date    | Event    |  Location   | Links
--------|----------|-------------|--------
Jun 8 - 11, 2023 | Gulaschprogrammiernacht | Karlsruhe, Germany | [Schedule](https://cfp.gulas.ch/gpn21/talk/QJ8DYB/), [Slides](https://speakerdeck.com/parttimenerd/instrument-to-remove-using-java-agents-for-fun-and-profit), [Recording](https://www.youtube.com/watch?v=3cjDdXTKe1M)


Debugging Unveiled: Exploring Debugger Internals and Hidden Gems
-------
_Alternative title: Debugging Unveiled: Exploring Debugger Internals to Make You a Better Developer_

​​Debuggers are indispensable tools for Java developers, empowering them to conquer bugs and unravel complex systems. But have you ever wondered how they work? Curious about the implementation of features like conditional breakpoints and remote debugging? Wondering about all the cool features in modern IDEs, how they are implemented and how IDEs even communicate with your JVM?

Join me for a deep dive into debuggers, unlocking their secrets and hidden gems to maximize their potential.

_Reading material: [Debugging-related blog posts](https://mostlynerdless.de/blog/tag/jdwp/), [JDWP-tunnel](https://github.com/parttimenerd/jdwp), [Personal talk page](https://mostlynerdless.de/java-debugging-talk/)_

[![Slides](https://mostlynerdless.de/files/blog/231122-085929.png)](https://speakerdeck.com/parttimenerd/debugging-unveiled)

Date    | Event    |  Location   | Links
--------|----------|-------------|--------
Feb 21 - 23, 2024 | [ConFoo](https://confoo.ca/en/2024) | Montreal, Canada | [Schedule](https://confoo.ca/en/2024/session/exploring-debugger-internals-to-make-you-a-better-developer)
Nov 7, 2023 | [JUG Karlsruhe](https://jug-karlsruhe.de/) | Karlsruhe, Germany | [Schedule](https://jug-karlsruhe.de/content/debugging/), [Slides](https://speakerdeck.com/parttimenerd/debugging-unveiled)
Oct 12, 2023 | [JUG Darmstadt](https://www.jug-da.de/) | Darmstadt, Germany | [Schedule](https://www.jug-da.de/2023/10/Debugging-Unveiled/), [Slides](https://speakerdeck.com/parttimenerd/debugging-unveiled-exploring-debugger-internals-to-make-you-a-better-developer)

