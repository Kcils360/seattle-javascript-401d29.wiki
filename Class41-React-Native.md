Today's reading was about React Native and how to get started.  I'm super looking forward to using React Native this week to play with my celly.  According to the reading,it's very similar to React, except just a few new Native components that i'll need to learn about.

My biggest takeaway was learning about Expo CLI.  How cool that I can fire up the app in the terminal, connect my phone to the wifi and scan a QR code, and my app is there, in realtime on the phone!  What a great development environment.  I hope it's fast too, i've spent some time in an emulator, developing in Xamarin and that was super slow.  

Here's some code for a basic Hello World app:

    import React, { Component } from 'react';
    import { Text, View } from 'react-native';

    export default class HelloWorldApp extends Component {
      render() {
        return (
          <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
            <Text>This iPhone sux</Text>
          </View>
        );
      }
    }