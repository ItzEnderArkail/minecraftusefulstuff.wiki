Minecraft doesn't always use the same java version for all existing versions of the game so get the right one for it

**Make sure to also choose the right architecture, the OS and especifically to be JRE(it is lighter and there's no performance difference)**
***

For 1.16.5 and below, Java 8 https://adoptium.net/es/temurin/releases/?package=jre&version=8

For 1.17 to 1.20.4, Java 17 https://adoptium.net/temurin/releases/?package=jre&version=17

For 1.20.5 and above, Java 21 or 22 https://adoptium.net/temurin/releases/?package=jre&version=21

***

Temurin Java offers the best performance over all other types(tested myself) forge 1.20.1 gives around 60-80 more fps than graalvm and 170-240 more fps than normal java

Once you have it downloaded i recommend creating a folder called Java inside the folder where your launcher is and extract the java program there, once you do that you can go to your launcher > click browse > go to the java folder and the version > bin then choose javaw