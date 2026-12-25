# Energy monitor Android app

Android app for a home energy monitor, written in Java. It uses AWS Amplify for login (Cognito) and the API.

The device firmware is in [energy-monitor-firmware](https://github.com/nhathoangbui123/energy-monitor-firmware).

## Features

- Register and log in
- Three tabs for energy readings and devices
- Charts and progress bars for energy data

## Requirements

- Android Studio with Android SDK 32 (the app supports Android 5.0 and later)
- An AWS account and the [Amplify CLI](https://docs.amplify.aws/)

## Set up

The Amplify config files are not in this repository, so create your own backend first:

```bash
cd DATN
amplify init
amplify push
```

This creates `amplifyconfiguration.json` and `awsconfiguration.json` in `app/src/main/res/raw`. Then open the `DATN` folder in Android Studio and run the app.

## Main libraries

- AWS Amplify 1.35.2
- MPAndroidChart 3.1.0
- CircularProgressBar 3.1.0
