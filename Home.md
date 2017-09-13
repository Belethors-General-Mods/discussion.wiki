Belethor's General Mods
=======================

[-link to website-](https://github.com/Belethors-General-Mods)

Extract mod data:
```sh
cd src
./grc_conv.py ../GEMS-src/index.html ../out/modlist.yml
```


Current Roadmap
---------------

- [ ] **Tools for development**
	- [ ] Database [modlist](out/modlist.yml) [dlc list](src/dlc.yml)
		- [x] extraxt DLCs and original modlist
		- [ ] import mods
			- [ ] manually
			- [ ] nexus
			- [ ] steam
			- [ ] bethesda
		- [ ] export mod data
			- [ ] human readable
			- [ ] \[in format for web\]
		- [ ] assign tags to mods, based on tag list
			- [ ] nexus
			- [ ] steam
			- [ ] bethesda
	- [ ] Tags [taglist](src/taglist.xml)
		- [ ] Tag-editor
			- [ ] list tags
			- [ ] add
				- [ ] auto-sort
			- [ ] delete
			- [ ] sort
			- [ ] edit
				- [ ] print details
				- [ ] id
				- [ ] name
				- [ ] gems
				- [ ] nexus
				- [ ] steam
				- [ ] bethesda
			- [ ] list unused IDs
			- [ ] extend list, if needed
		- [ ] pair \[GRC\] tags with
			- [ ] nexus
			- [ ] steam
			- [ ] bethesda
- [ ] **Website** via GitHub
	- [ ] Front end
		- [ ] basic list display
		- [ ] basic filtering
	- [ ] Back end
		- [ ] GitHub pages up
		- [ ] Generated page
- [ ] **Misc**
	- [x] Set up a proper GH org
		- [x] Decide on a name
	- [ ] Separate work into repos