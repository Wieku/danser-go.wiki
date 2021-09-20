# How to setup danser!

## 1. Download the latest executable:
#### &nbsp;&nbsp;&nbsp;&nbsp; Download the latest danser version **[HERE](https://github.com/Wieku/danser-go/releases)**:
#### &nbsp;&nbsp;&nbsp;&nbsp; Make sure it is the `danser-x.y.z-os.zip` where `os` is your OS version.

## 2. Extract the zip file:
#### &nbsp;&nbsp;&nbsp;&nbsp; Once you have downloaded the zip file, go to your file browser of choice and extract it into a reasonable location (such as Documents or Desktop).
#### &nbsp;&nbsp;&nbsp;&nbsp; After that your folder should look like this:
<img src="https://meloons.xyz/danser/images/extracted.png" alt="Extracted danser folder"/>

## 3. Open a command line application:
#### &nbsp;&nbsp;&nbsp;&nbsp; Once danser is installed you will need to open a command line app in the folder you extracted it into.
#### &nbsp;&nbsp;&nbsp;&nbsp; This can be done on windows by going to the folder, clicking the address bar, and entering `powershell`. As shown below:
<img src="https://meloons.xyz/danser/images/powershell.gif" alt="Opening powershell into danser folder"/>

## 4. Run danser for the first time:
#### &nbsp;&nbsp;&nbsp;&nbsp; While you are in the command line, simply type `./danser -md5 0` and hit enter, danser will then generate a database with all of your osu! songs as well as a `settings.json` file, this is how your folder should look like now:
<img src="https://meloons.xyz/danser/images/ran.png" alt="Files after running danser for the first time"/>

#### &nbsp;&nbsp;&nbsp;&nbsp; If danser didn't make a `danser.db` file, than it means that your osu! directory is in an irregular folder, the fix is easy however, simply open the `settings.json` file and change the `OsuSongsDirectory` as well as the `OsuSkinsDirectory` to the folder of your osu! installation, in the section that looks like this:
```json
"General": {
	"OsuSongsDir": "C:\\Users\\User\\AppData\\Local\\osu!\\Songs",
	"OsuSkinsDir": "C:\\Users\\User\\AppData\\Local\\osu!\\Skins",
	"DiscordPresenceOn": true,
	"UnpackOszFiles": true
},
```
&nbsp;&nbsp;&nbsp;&nbsp; **NOTE: Make sure to include the double backslashes `\\`, or else your danser will not run!**

#### &nbsp;&nbsp;&nbsp;&nbsp; After doing so, rerun `./danser -md5 0`

## 5. Running your maps!
#### &nbsp;&nbsp;&nbsp;&nbsp; Danser is now successfully set up!, to run your maps, use the command format of 
```bash
./danser <arguments>
```
#### whilst you are in the command line!

#### A list of arguments can be found **[HERE](https://github.com/Wieku/danser-go/blob/master/README.md#run-arguments)**!

## Thank you for reading!
