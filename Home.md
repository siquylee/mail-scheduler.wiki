# Installation
- Go to [Mail Scheduler folder](https://drive.google.com/drive/folders/1SOYbC_N6VRordHwgPoSmwwJGdZECeRj1?usp=sharing)
- Copy 2 `Mail Scheduler` files (Google Spreadsheet & Form file) to **your own Google Drive** (You might rename the copied files)
- Open `Mail Scheduler` spreadsheet file
- The script will add an additional menu named `Mail Scheduler` in Google Spreadsheet app menu
- Click `Mail Scheduler\Install script` menu item
- You'll see one of the authorization dialogs shown here when it is run.

## Add new mail schedule

- Open data entry form by selecting `Form\Go to live form` in Google Spreadsheet app menu
- Input necessary information for scheduling/recurring emails

## Update existing mail schedule 

- Find the associated row in Google spreadsheet file then edit data. Do not update or delete **Uid** & **Execution** column values

## Delete existing mail schedule

- Just delete the correspondent row in Google spreadsheet file

## Change default timezone

The script operates within `(GMT+07:00) Hanoi` zone by default. To change default timezone
- Open Google script editor by choosing `Tools\Script editor` in Google spreadsheet app
- Within Google script editor , choose `File\Project properties` then select `Info` tab
