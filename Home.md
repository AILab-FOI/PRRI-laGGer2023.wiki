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

## Game selection & testing
Trenutna ideja je naći abandonware igre koje nisu *pre* GPU intensive.
### Members
- Tin Šiško
- Mišo Zagorec

## Dokumentacija
Svako svoje kreira svoje, kasnije će biti mergano sve u jedno. Plan je svaki section ima svoj GitHub wiki page.

Setting up Development environment
---------------------------------
After setting up your VM, we will now setup the development environment for it.  
Prerequisites: ran `install.sh`, `start_root_first.sh`, `start.sh` & port forwarded without errors.

1. Go into your favourite IDE or just use git to clone this repo into a folder.
2. Launch your VM and log in.
3. Go to devices -> Shared folders -> Shared folder settings -> Click the small icon on the right with the plus sign to add a folder
4. Folder path: Other -> navigate to where you cloned the repo
5. Folder name: laGGer-dev
6. Auto-mount & Make Permanent is checked
7. Ok & apply
8. In the VM `cd /media` & then `ls`
9. If you see the folder `sf_laGGer-dev` you're almost there
10. In the VM `sudo adduser $USER vboxsf`
11. Reboot VM
12. In the VM `cd /media` & `cd /sf_laGGer-dev` & `ls`
13. If all files are visible, you're ready to develop
14. Develop laGGer and take over the world
