## Hardware Requirements
Minimum versions for Android / iOS are documented in [react native's readme](https://github.com/facebook/react-native).  
**Android 4.1 ‘Jelly Bean’ (API 16)**  
**iOS 8.0**  
According to the react-native 0.56 changelog, the minimum iOS required version was changed to iOS 9, despite what the readme currently says (at the time of this guide's writing). This project is currently using react-native 0.55, so keep that in mind if you decide to upgrade.  
In either case, _it is not necessary to use physical devices to run the project_. You can either use an Android emulator or Xcode's iOS simulator.  
Importantly, you'll need a Mac if you intend to compile and publish react native code targeting iOS.

## Environment
In order to run this project, first setup your React Native environment:  
**https://facebook.github.io/react-native/docs/getting-started.html**  
Click the **Building Projects with Native Code** tab and choose your platform; follow the instructions there.  

## Running the Code
Go to the project's root and run `yarn install`, followed by `react-native link`.  
For Android, run `react-native run-android` with an open emulator or an Android device connected to your computer.  
For iOS, run `react-native run-ios` and the simulator should appear automatically.

## Other Important Things
- This project uses react-native 0.55 because version 0.56 doesn't work in Windows ([reference](https://github.com/facebook/react-native/issues/19953)).
- Libraries with native dependencies written in Swift don't really work anymore ([reference](https://github.com/react-community/react-native-maps/issues/2218)). If you need to add libraries like react-native-charts-wrapper to your project, you'll have to configure them manually for iOS.
- There are both a `.prettierrc` and a `.editorconfig` at the root of this file. you should install the Prettier and EditorConfig extensions/plugins for your code editor to use them.