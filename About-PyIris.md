# What is PyIris?

The PyIris project is a modular, stealthy and flexible remote-access-toolkit. It allows users to dynamically build, generate and encode remote-access-trojan payloads (referred to as scouts) by loading and unloading specific modules (referred to as components), that grant scouts specific features. This allows you to cut down on file size and only use the essential features that your payload requires making it less likely for antivirus to detect the scout. 

For example lets say you want to compromise a host and only log keystroke data from them while also having the ability to upload and execute files on the compromised host. You wouldn't need a Meterpreter to do that, that would be overkill. During the generation phase PyIris allows you to load just the "keylogger", "file upload" and "file execution" components onto the payload granting it these specific abilities. Not only that but it also features dynamic stackable payload encryption. The framework is designed to be highly customizable to allow you to create very specific payloads for very specific use cases or generic payloads for generic use cases.

# What can PyIris do?

- Manage multiple payload instances
- Stack layers of encryption on top of payload source code to obfuscate it
- Allow users to have extensive control over the many features that a payload can have loaded
- Target both windows and linux systems (Although it is more limited when going up against linux systems)
- Essentially its a metasploit meterpreter/Powershell Empire/ generic remote access toolkit with the added benefit of insane payload customizability.

# Why did I build PyIris?

Mostly for fun and to test the upper limits of python in the realm of malware and remote-access-toolkits. However the main reason I wrote this was because of the fact that usually whenever I needed a payload to drop on a compromised host I usually would only need a few bits of functionality. Most tools out there package all the functionality into one payload which would increase the payload size and its chances of being detected by AV. Therefore I decided to create a framework that would give a huge amount of flexibility in the process of generating the payload, going so far as to allowing the user to have extensive control over what exact features the payload should have

# History trivia of PyIris

PyIris is actually the third version of this long cyber sec project that I started just for fun. The original "1.0" version was called "Firedoor", a static remote access toolkit that featured one payload and a simple server that could handle multiple instances. The next iteration "2.0" was called "Maelstrom". This iteration expanded on the payload and created preset payloads that had built in functions for different purposes but it was still nowhere near the level of PyIris' customizability. Finally the last version "3.0" what we currently are at is "PyIris" the dynamic toolkit we have now. So technically this buggy framework should be in the "3.y.z" semantic versioning iteration now.