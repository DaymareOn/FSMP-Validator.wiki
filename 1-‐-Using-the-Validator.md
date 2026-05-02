# Requirements
In VS Code, install the following extensions:
- https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml
- https://marketplace.visualstudio.com/items?itemName=datho7561.vscode-lemminx-schematron

The Schematron extension needs to enable java 17+ in VS Code. Make sure java is installed, and then in VS Code:
Ctrl-Maj-P, Open User Settings (JSON), and add this:

Under windows:
>     {
>     "xml.server.preferBinary": false,
>     "xml.java.home": "E:\\Program Files\\Java\\jdk-17.0.5"
>     }

Under linux:
>     {
>     "xml.server.preferBinary": false,
>     "xml.java.home": "/usr/lib/jvm/java-17-openjdk-amd64"
>     }

# Using it

To use the online version (always up to date), use this header in your XMLs:
>     <?xml version="1.0" encoding="UTF-8"?>
>     <?xml-model href="https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/refs/heads/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.sch" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
>     <system xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="FSMP-Validator" xsi:schemaLocation="FSMP-Validator https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd">

Now, you'll have information, advices, errors warnings while you edit your xml.

# Just exploring the xsd without all that?
This is a web-base viewer: https://xsdviewer.com/
