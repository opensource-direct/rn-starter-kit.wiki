# Bottom Navigation Bar with Stack Layer

Install library terlebih dahulu

```.sh
yarn add @react-navigation/bottom-tabs 

cd ios/
pod install
```

Lalu ikuti kodingan berikut di `Apps.js`

```.js
import * as React from 'react';
import { View, Text, Pressable } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

function HomeScreen({ navigation }) {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Pressable
        onPress={() => {
          navigation.navigate('Details')
        }}      
      > 
        <View
          style={{ 
            backgroundColor: 'orange',
            borderRadius: 8
          }}
        >
          <Text style={{ padding: 10, color: 'white', fontWeight: 'bold' }}>Detail Page</Text>
        </View>
      </Pressable>
    </View>
  );
}

function DetailsScreen() {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Selamat Datang di Details Screen</Text>
    </View>
  );
}

const Tab = createBottomTabNavigator();

function App() {
  return (
    <NavigationContainer>
      <Tab.Navigator>
        <Tab.Screen name="Home" component={HomeScreen} />
        <Tab.Screen name="Details" component={DetailsScreen} />
      </Tab.Navigator>
    </NavigationContainer>
  );
}

export default App;
```

https://github.com/aspsptyd/rn-research-for-dev/assets/98740335/395b2daf-e840-4c95-be14-38ff5bd431fc

