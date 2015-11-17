##### What is pyfa?
Pyfa is the python fitting assistant; it's a fitting tool for EVE Online that allows you to calculate the stats of any possible combination of ships and modules without having to buy them all in-game.

##### How Do I Import Fits Into EVE
* See [HTML Export](HTML-Export), or
* [Import / Export](Import-and-Export) for more general import/export options:
    
##### How Do I Get Visual Separation of Racks?
See [Visual Racks](Visual-Racks)

##### How do I add fleet bonuses?
Right click on a fit and click on the position you want to assign it to.

##### How do I project a whole fit?
Drag the fit from the fit browser into the projected effects window.

##### How do I add implants on a character instead of a fit?
This is currently not possible.

##### I found a bug / X is calculated wrong / This doesn't match what EVE says
Double check  everything - fitting, skills, implants, boosters, gang links, etc. The attributes for all ships and modules come directly from the EVE client, and most of these questions arise from user error. If you still feel that there is an issue with the way something is calculated, please post on issue on Pyfa's [issue tracker](https://github.com/DarkFenX/Pyfa/issues) (make sure that it hasn't already been reported) or in the Pyfa thread on the EVE Online forums. Please be as detailed as possible, posting your fitting, skills being used (custom, All V, etc), expected and actual result, reproduction steps, etc.

##### Requirements for Running Pyfa From Source
* [Python 2.7](http://www.python.org/)
* [wxPython 3.0](http://www.wxpython.org/download.php) (earlier versions starting from 2.8 may work too)
* [SQLAlchemy](http://www.sqlalchemy.org/)
* [Requests](http://python-requests.org)
* [dateutil](https://labix.org/python-dateutil) (used for update notifications)
* [Matplotlib](http://matplotlib.sourceforge.net/)* (for some Linux distributions, you may need to install separate wxPython bindings, such as `python-matplotlib-wx`)
* [NumPy](http://numpy.scipy.org/)*

\* Optional - required only for DPS graphing support

##### APIs and Trust
Pyfa is open-source software - anyone can look at the code behind it and verify that Pyfa is not hoarding API keys. If you still don't trust it, then don't use it. =)
