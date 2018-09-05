To get your keysigning certificate ready we'll be using `keytool`, which is a standard part of the java sdk.  

There is two ways to get this key:
- Android Studio
- Terminal

For Android Studio:
- Open up studio and go to `build > Generate Signed APK`
- Under `Key store path`, select `Create new...`
- Select a location for the certificate to be saved
- Set a password for the store
- Set an alias for your key. It can be anything, I would make this `Ditra`
- Give it a password (can be same as above)
- Leave the validity alone
- Fill in at least one part of the certificate data

For Terminal:
- Run the following:
  - >keytool -genkey -v -keystore /path/to/key.jks -alias alias_name_here -keyalg RSA -keysize 2048 -validity 10000

Now that your keystore is made, you need a `key.properties` file in the root of your `android` folder.  

[Go here to see how to make your `key.properties` file.]()