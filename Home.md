Welcome to the PRRI-laGGer2023 wiki!

# Roles:

## Grafički design
Cyberpunk stil, prva stvar je login screen(Figma pa implementacija)
### Members(2)
- David Slavik
- Ivan Kerovec

## Garbage collection
Nebi trebalo biti preteško, two-way communication sa serverom(JS/Python), ako nestane focus sa tab-a da se započne timeout od (20)min te nakon što istekne, gasi se instanca na serveru. 
### Members
- Fran Geček
- Nikola Bešenski
- Hari Mičić

## Web Dev
Modifikacija postojeće stranice, pitati da li se može koristiti kakav web framework(da baš nije čisto HTML/CSS/JS)
### Members(5)
- Nikola Huzjak
- Ivan Kerovec
- David Slavik
- Luka Brleković

## Ažuriranje 
Github skripte, nakon pusheva na main branch valjda se pokreće skripta za deploy i update?!?!?! Kad se pusha daje se notifikacija da se stranica update-a, save your progress, etc. 
### Members
- Dominik Cvitković
- Hrvoje Lukšić
- Gabrijel Dubić
- David Škudar

## User system/login
Treba kreirati bazu podataka, trenutna ideja je docker container. 
### Members 
- Nikola Huzjak 
- Luka Brleković
- Nikola Bešenski
- David Škudar

## Chat system
Web socketi.
### Members
- Karlo Hajdinjak
- Teodor Kolar

## Audio 
Linux audio, glhf
### Members 
- Fran Geček
- Mišo Zagorec
- Hrvoje Lukšić

## Game selection & testing
Trenutna ideja je naći abandonware igre koje nisu *pre* GPU intensive.
### Members
- Tin Šiško
- Mišo Zagorec

## Dokumentacija
Svako svoje kreira svoje, kasnije će biti mergano sve u jedno. Plan je svaki section ima svoj GitHub wiki page.


Setting up the VM
-----------------------
1. Copy the .vdi file somewhere on your device
2. Launch your virtualbox software(in our case Oracle VM VirtualBox)
3. 'New' button
    - Name: laGGer
    - Type: Linux
    - Version: Debian(64-bit), next
    - Memory & CPU whatever(reccomend 4096MB & min 2CPU), next
    - Use an Existing Virtual Hard Disk File -> Choose -> Add -> Find the .vdi and choose it
    - Finish
4. Start the VM & login
5. `cd src`
6. `./install.sh`
7. Shut down VM and run one of the scripts above to forward your ports.
8. Run the `start_root_first.sh` & `start.sh`
9. Visit `http://localhost:49998/list_catridges?player_id=player2`
10. You should be able to see the list of available games


Setting up Development environment
---------------------------------
After setting up your VM, we will now setup the development environment for it.  
Prerequisites: ran `install.sh`, `start_root_first.sh`, `start.sh` & port forwarded without errors, aka did the instructions above successfully.

1. Go into your favourite IDE or just use git to clone this repo into a folder. (If in VSCode, don't forget to change branches)
2. Launch your VM and log in.
3. Go to devices -> Shared folders -> Shared folder settings -> Click the small icon on the right with the plus sign to add a folder
    - Folder path: Other -> navigate to where you cloned the repo
    - Folder name: laGGer-dev
    - Auto-mount & Make Permanent is checked
    - Ok & apply
4. In the VM `cd /media` & then `ls`
5. If you see the folder `sf_laGGer-dev` you're almost there
6. In the VM `sudo adduser $USER vboxsf`
7. Reboot VM
8. In the VM `cd /media` & `cd sf_laGGer-dev` & `ls`
9. If all files are visible, `cp zsync.sh /home/lagger/src/`
10. `cd ~` & `sudo apt-get install rsync`
11. Test by creating a file in your shared folder(not on the VM) & run `./zsync.sh` in the `src` folder, if you get an error like `bash\r`, change the files line ending from CRLF to LF (easy in VSCode)
12. Develop laGGer and take over the world


Note: if you encounter error such as `/usr/bin/env: 'bash\r': No such file or directory` after cloning git repository and running shell scripts, it is because of CRLF - LF incompatibility.
In VS Code, you can check if your files use CRLF instead of LF.

![image](https://user-images.githubusercontent.com/76417428/228817680-00b83e91-e1fc-41ba-b695-c97788dbd5ac.png)

This is simple to fix, just run:

```
git config --global core.eol lf
git config --global core.autocrlf input
git rm -rf --cached . 
git reset --hard HEAD
```

All repo files you cloned should be LF now and you should be able to run shell scripts without any errors.