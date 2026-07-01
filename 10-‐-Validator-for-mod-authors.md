This is for mod authors!

If you are a player needing support, or a modlist maintainer, you will be better served by the validator included in FSMP:
`smp report` in the console will produce a report (errors only by default; use `smp report warnings` for the full report including warnings and info) that you can find in your logs folder — see [Validating your mods with smp report](https://github.com/DaymareOn/hdtSMP64/wiki/11-%E2%80%90-Validating-your-mods-with-smp-report).

# Requirements
You need an editor.
- Notepad++ allows to validate by using the xsd file (XML Schema Definition),
- VS Code adds to this the ability to use the sch file (Schematron), which provides smarter constraints.


In VS Code, install the following extensions:
- https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml
- https://marketplace.visualstudio.com/items?itemName=datho7561.vscode-lemminx-schematron

The Schematron extension needs to enable java 17+ in VS Code. Make sure java is installed, and then in VS Code:
Ctrl-Shift-P, Open User Settings (JSON), and add this:

Under windows:
>     {
>     "xml.server.preferBinary": false,
>     "xml.java.home": "C:\\Users\\david\\Downloads\\openjdk-26.0.1_windows-x64_bin\\jdk-26.0.1"
>     }
This is an example with my path.
To install: https://download.java.net/java/GA/jdk26.0.1/458fda22e4c54d5ba572ab8d2b22eb83/8/GPL/openjdk-26.0.1_windows-x64_bin.zip


Under linux:
>     {
>     "xml.server.preferBinary": false,
>     "xml.java.home": "/usr/lib/jvm/java-17-openjdk-amd64"
>     }
This is an example with my path.

# Using it

To use the online version (always up to date), use this header in your XMLs:
>     <?xml version="1.0" encoding="UTF-8"?>
>     <?xml-model href="https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/refs/heads/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.sch" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
>     <system xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="FSMP-Validator" xsi:schemaLocation="FSMP-Validator https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd">

Now, you'll have information, advices, errors warnings while you edit your xml.

# Just exploring the xsd (XML Schema Definition) without all that?
This is a web-base viewer: https://xsdviewer.com/
