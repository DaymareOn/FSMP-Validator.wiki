The validator built into FSMP is documented on the hdtSMP64 wiki:
**[Validating your mods with smp report](https://github.com/DaymareOn/hdtSMP64/wiki/11-%E2%80%90-Validating-your-mods-with-smp-report)**

In short: open the in-game console and type `smp report`. It looks at all your NIFs and all your physics XML files, and writes a report of the **errors** it finds to the folder where your skse64.log lives (type `smp report warnings` instead if you also want warnings and info):
`Documents\My Games\Skyrim Special Edition\SKSE\hdtSMP64_validation_<timestamp>.log`

If you need help, provide this report together with your hdtSMP64.log.

The report's checks are driven by the XSD (XML Schema Definition) and .sch (Schematron) files provided with FSMP — the ones maintained in this repository. You can enrich the report just by enriching these files.
