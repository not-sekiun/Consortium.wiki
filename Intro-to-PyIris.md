# Disclaimer

So first to get this out of the way, I am in no way legally responsible for whatever you do with this framework. But secondly, I will also advise against using this framework in any sort of "professional" capacity. Ultimately I started this project for fun as a passion project to help teach myself python. This project was never intended to be seriously used. If you came here expecting to build the next APT you will be sorely disappointed. However this RAT is still somewhat potent enough to be used so again I will advise against using this toolkit illegally.

# Intro to PyIris

## Definition (But what IS PyIris???)

> PyIris is a modular post exploitation remote access toolkit. It allows you to dynamically build and administer feature rich remote access trojans over a variety of networking protocols

The official definition is a bit condensed and unclear so Ill go over each part of the definition in greater detail : 

> **remote access toolkit**

At its core PyIris is a toolkit that deals with the creation and administration of remote access trojans (RATs). It is similar in functionality to Empire, Metaploits meterpreter or CobaltStrike

> **post exploitation**

PyIris does not feature any exploitative capabilities. It is NOT an exploit kit and probably will never be. It was designed simply to allow for the creation and usage of RATs on already compromised systems

> **feature rich**

PyIris is designed to be more than just a simple remote shell. Its RATs contain an abundant amount of features from audio recording to keystroke injection, remote python code execution and more. While its entire catalogue may be lacking at the present moment I intend to add more features to it over time

> **dynamically build**

PyIris takes a modular approach to building RATs. Each function of PyIris' RATs (ie file encryption, screenshotting, screen streaming, etc) are separated into discrete pieces of self contained code called "components". The process of creating a RAT is modular. Like stacking legos onto a base structure you can pick and choose exactly which features you want to include in the payload you generate and which ones you want to leave out. There are several motivations for doing something like this.

* **Signature evasion** — The ability to choose what features to include and in which order (in the source code) provides a sort of quasi polymorphism. This ensures that each RAT has at least a differing file signature. (I may choose to expand on this sort of modularity to add some form of true polymorphism in later updates of PyIris)
* **Heuristic trigger reduction** — Some features are more prone to triggering AV through heuristic analysis than others. By choosing to leave them out you can create quieter RATs to gain an initial foothold on your target.
* **File size reduction** — Ill have to admit, Im kind of a dumbass for choosing to write this in Python (but its my project damn it so Ill do what I want). Since most operating systems dont come with a python 3 interpreter pre-installed it is necessary to freeze and pack the payloads into self contained executables. The packing process can cause payloads to reach enormous sizes. Since not every feature of the RAT may be necessary (ie features like changing the wallpaper or messing with system audio), they can be removed to reduce file size
* **Flexibility** — Maybe you dont want a reverse shell. Maybe you just want a keylogger that can just happen to also exfiltrate stored browser credentials. I doubt theres anything out there so specific. Your only options would be to either setup 2 separate payloads, use a much larger feature rich payload (which has a load of other unnecessary features tacked on that increase file size and AV detection) or code your own payload (who has time for that? lol). PyIris aims to solve this by introducing modularity into the mix to allow you to build what you please.

# Basic PyIris terminology

# The PyIris workflow
