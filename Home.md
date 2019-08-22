# Welcome to The PyIris Project Wiki

This is the official wiki documenting all of PyIris' functions, features, usage, installation, history and inner workings.

The PyIris project is a modular, stealthy and flexible remote-access-toolkit. It allows users to dynamically build, generate and encode remote-access-trojan payloads (referred to as scouts) by loading and unloading specific modules (referred to as components), that grant scouts specific features. This allows you to cut down on file size and only use the essential features that your payload requires making it less likely for antivirus to detect the scout. 

For example lets say you want to compromise a host and log keystroke data from them while also having the ability to upload and execute files on the compromised host. You wouldn't need a Meterpreter to do that, that would be overkill. During the generation phase PyIris allows you to load the "keylogger", "file upload" and "file execution" components onto the payload granting it these specific abilities. Not only that but it also features dynamic stackable payload encryption. The framework is designed to be highly customizable to allow you to create very specific payloads for very specific use cases or generic payloads for generic use cases.
