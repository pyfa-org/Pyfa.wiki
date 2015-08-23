**Note: this document is meant for developers. If you have no interest in pyfa development, then this doesn't offer you much**

Each time EVE is updated, pyfa may need to be updated too. This document covers only the most basic activities. Please remember that sometimes more work is needed to update pyfa properly.

## Preparing the Data

For this to work, you must have [Phobos](https://github.com/DarkFenX/Phobos) downloaded and extracted, as well as [reverence](https://github.com/ntt/reverence) installed. You should also switch the git branch to whichever one has the database that you want to compare to. And finally, you should open the EVE client and tab to the market to cache it. This ensures that you have proper data in your cache. 

pyfa has a script located at `scripts/prep_data.py` that will do three things: dump the data using Phobos, convert the data to a SQLite database, and created a difference log of the newly created database and the one currently located at `staticdata/eve.db`.

You should invoke this script as so: `python2 prep_data.py -e C:\path\to\EVE -d C:\path\to\dump -p C:\path\to\Phobos`. Reverence should automatically find your clients cache directory and shared resource directory. If not, you can supply them with the `-c` and `-r` options respectively. Additionally, if you're trying to dump SISI data, use the `-s` flag.

### Manual method
The `prep_data.py` script simply links three processes together. If you wish to have more control over the scripts, you may call them individually. 

Use `Phobos/run.py` to dump data (if dumping from Singularity client, add `--server=singularity` to options) 

    python run.py --eve="~/.wine_eve/drive_c/Program Files/CCP/EVE/" --cache="~/.wine_eve/drive_c/users/"$USER"/Local Settings/Application Data/CCP/EVE/c_program_files_ccp_eve_tranquility/" --json=~/Desktop/phobos_dump_tq

Using `scripts/jsonToSql.py` script, convert data into suitable to pyfa format (yes, all four slashes are needed there):

    python jsonToSql.py --json=~/Desktop/phobos_dump_tq/ --db=sqlite:////home/$USER/Desktop/eve.db

Using `scripts/itemDiff.py` script, compare existing and new databases:

    python itemDiff.py --old=../../../staticdata/eve.db --new=~/Desktop/eve.db > ~/Desktop/diff

## pyfa Update

When you prepped the data, you also generated a diff file outlining the differences between the old database and the new database. If this file is empty, then no update is needed. Otherwise, please continue.

### Database

Copy eve.db into staticdata folder of pyfa.

### Effects

Go through diff file. For each item with added effects, you should verify already implemented effects or implement missing ones. Let's take Rubicon 1.3's Breacher change as example:

    [*] Breacher
      [-|y] shipSmallMissileEMDmgMF2
      [-|y] shipSmallMissileExpDmgMF2
      [-|y] shipSmallMissileKinDmgMF2
      [-|y] shipSmallMissileThermDmgMF2
      [+|n] shipMissileRoFMF2
      [*] agility: 3.16 => 3.18
      [*] maxVelocity: 350.0 => 360.0
      [*] powerOutput: 35.0 => 37.0
      [*] shipBonusMF2: 5.0 => -5.0

Here damage bonus was replaced with rate of fire bonus. The process of creating effects in pyfa is described at [Writing Effects](Writing-Effects-in-Pyfa).

After you've finished writing new effects, remove effects which are no longer used. You can identify them using `scripts/effectUsedBy.py`: (note that Python 3 must be used because :reasons:)

    python3 effectUsedBy.py --database=../staticdata/eve.db

It also goes through effects' .py files and prints by which items this effect is used, which eases maintenance and testing.

### Market overrides
There may be cases when test items used in EVE end up in the dump. pyfa should not show these. In these cases, open `service/market.py` and add it to `ITEMS_FORCEPUBLISHED` dictionary as key with False value. There are multiple other settings to control what's shown and where, and they are pretty much self-explanatory.

### Versioning
Open `config.py` and update `version`, `tag`, `expansionName` and `expansionVersion` variables according to [versioning guidelines](Versioning).

## Distributives

### Clean copies of resources
To make distributives for all 3 platforms, you will need clean version of pyfa and its skeletons. It might be good idea to store them in separate folder:

    git clone https://github.com/DarkFenX/Pyfa.git
    git clone https://github.com/DarkFenX/Pyfa-skel.git

Each time before you're going to make distributive, make sure these copies are updated, on the correct branch, and then run `git clean -fdx` in both. This will erase anything that is not strictly in the repository, hence why it's a good idea to have a pyfa repository to base distributives off of separate from your working repository. 

### Generating distributives

Switch current working directory to `scripts/` of your main working copy (not the read-only clean variants), and run following command: (note that windows will strip permissions from Mac build and break the package, it's best to do this in Linux or Mac)

    python dist.py -b /path/to/pyfa-ro/ -s /path/to/pyfa-skel/ -d /path/to/destination -z

The script should name the resulting archives automatically, but for reference: naming conventions are `pyfa-<version>-<lowercased expansionName>-<expansionVersion>-<platform>.zip`. You can check already released versions for examples. If we are packaging a version that is not marked as "Stable" in `config.py`, then the git hash or a random ID will be used.

Use Inno Setup with `scripts/pyfa-setup.iss` to generate an installer for eve. You will need a Windows machine for this - copy the script put script to a folder that also contains the extracted `pyfa` directory. Edit versions in script itself and run it. Rename generated file according to conventions which were described earlier.