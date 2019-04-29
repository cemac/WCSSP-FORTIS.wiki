# Running Gen Users

APG requires sudo - if your employer doesn't allow sudo

* spin up lightweight VM via google cloud (ubuntu LTS reccomended)
* ssh in
* `sudo apt-get install <fav editor>`
* `sudo apt-get install apg`
* `sudo apt-get install git`
* `git clone https://github.com/cemac/WCSSP-FORTIS.git`
* cd into repo and edit gen users accordingly
* `./gen_users.sh`
* scp file to desired server