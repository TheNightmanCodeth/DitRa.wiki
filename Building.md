# Getting Started
Make sure you [install flutter](https://flutter.io/get-started/install/) for your platform.  

**Grab the source**  
`git clone https://github.com/TheNightmanCodeth/DitRa.git` 

**Generate your secrets.json**
[Check out this page of the wiki for instructions on generating your secrets.json](https://github.com/TheNightmanCodeth/DitRa/wiki/Generating-Secrets.json)

## Optional

**Generate a keysign certificate**
[Check out this page of the wiki for instructions on setting up your keysigning certificate](https://github.com/TheNightmanCodeth/DitRa/wiki/Creating-keysign-certificate)

**Create key.properties file**
[Check out this page of the wiki for instructions on creating a key.properties file](https://github.com/TheNightmanCodeth/DitRa/wiki/Creating-a-key.properties-file)

# Building
> DitRa will run on iOS and Android, the setup is very similar on both so I will keep it to just this one section on building.

**Running/Debugging**

If you're only running the app to test a feature/bugfix, you should run the app using `flutter run`. Flutter will connect to any iOS or Android device/emulator that is properly configured, running and connected and run the app.  
In android studio, just click the run button. In VSCode, you can open the terminal and type `flutter run`, or you can open the debug menu and `start debugging`. For XCode, I'm not sure, sorry. When running, you can press the hot reload button in Android Studio or VSCode, or press `r` in the terminal to quickly reload any changes you make while ditra is running. I've found some changes need a full restart. In that case, you can stop DitRa by either pressing the stop button or pressing `q`.  

**Building/Installing**  
  
Hop into a terminal and run `flutter build (ios/apk)` in the root directory