Throughout the years there have been reports from some folks of Pyfa randomly crashing on Windows. Here's a sample of the crash report:

    - -
    Problem signature:
    Problem Event Name:	APPCRASH
    Application Name:	pyfa.exe
    Application Version:	0.0.0.0
    Application Timestamp:	49180193
    Fault Module Name:	sqlalchemy.cresultproxy.pyd
    Fault Module Version:	0.0.0.0
    Fault Module Timestamp:	4e9b307d
    Exception Code:	c0000005
    Exception Offset:	000012aa
    OS Version:	6.1.7601.2.1.0.256.48
    Locale ID:	1035
    Additional Information 1:	0a9e
    Additional Information 2:	0a9e372d3b4ad19135b953a78882e789
    Additional Information 3:	0a9e
    Additional Information 4:	0a9e372d3b4ad19135b953a78882e789
    - -

See (https://github.com/DarkFenX/Pyfa/issues/6#issuecomment-27734372)[here] for possible reasons why this is happening (tl;dr: the module that Pyfa ships with is corrupt and needs to be rebuilt)

In the meantime, it should be safe to remove the offending files from the Pyfa directory:
* `sqlalchemy.cresultproxy.pyd`
* `sqlalchemy.cprocessors.pyd`