# A web browser without rendering engine for MCU

Welcome to the HoTMetaL wiki!

I know this is a great idea, but I am not very confident that I can finish it. 

So if you love the idea either and you have better resources to work it out. Fork me! You can always drop me a message at matianfu#gmail.com.

***

I want to build a web browser running on MCU, such as STM32F4. The idea sounds crazy since a web browser is really a big and complex monster, which is hungry for a lot of system resources.

Well, it may be not, if we strip off the web page rendering capabilities. What is the usefulness of a web browser that doesn't render?

We still have:

1. a Network library, including http.

2. a HTML/XML parser, a DOM tree builder.

3. a Javascript engine.

IMHO, there are three key factors securing the success of a paradigm-shifting idea.

1. There are plenty of developers who are familiar with the language. For example, Java for android, and here, Javascript for hotmetal.

2. A familiar language is not enough, a frequently used programming facilities must be there either, such as network connection api, json parsor, offline storage (sqlite), language libraries, etc. For android, this is the Apache Harmony, and for hotmetal, we want to incorporate mostly used javascript language capabilities and browser facilities.

3. Conform to standard as possible as you can, invent new apis only when it is absolutely necessary. 
It's not hard to bring up a virtual machine for certain scripting language. But how to let the programmer accessing local resource? Invent a new api? You finally got a set of new apis, which you may happily brand them as a new OS, but the developers are very reluctant to bet his effort on your new platform.

# System

Hardware component:

1. STM32F4, maybe STM32F429 Discovery preferred, for its roomy memory.

2. TI Wifi module, CC3100. or SIM800L gprs module.

Software component:

1. a http library required. Not determined, any suggestions?

2. a HTML5 parser required. probably gumbo-parser. test it.

3. a javascript engine. Duktape, easily compiled on stm32. test it more.

4. underlying facilities:

4.1 sdcard and fatfs, for files.

4.2 sqlite, may be needed.

4.3 usb (device) for debugging. (like adb)

# Open Issue

1. GUI. So far, my opinion is to implement a html5 canvas API, which is basically a bitmap Graphics library. And leave windowing system to js library.

2. How (html5/javascript) developers prefer to debug like they usually do for web development?

# References

A really good guide on how browser works.
http://taligarsiel.com/Projects/howbrowserswork1.htm


