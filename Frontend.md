Wir haben expo genutzt um das frontend zu bauen, als auch zu testen und zu deployen.

# Flow 1: abgemeldet
Wenn die Nutzer nicht angmeldet sind wird beim Starten der App ein willkommens-screen angezeigt und die Person kann sich entweder anmelden oder neu registrieren.

<img src="https://github.com/mobileappdevhm23/app-app-37/assets/23060293/d054e03b-0249-425d-816a-a96620c74b24" alt="Willkommens-screen" width="200"/>


# Flow 2: angemeldet
Sobald man angemeldet ist gelangt man in den zweiten Flow in dem man neue Aktivitäten finden und sich für diese anmelden kann, bereits zugesagte Aktivitäten sieht und eigene Aktivitäten erstellen kann.

# Navigation
Alle Navigatoren befinden sich in der `layout.tsx` Datei.
## logged out
Der gesamte erste Flow in dem Nutzer abgemeldet sind ist in einem Stack navigator zusammengefasst. 
Dieser Stack beinhaltet mehrere Screens die sich alle im `/pages` Ordner befinden.
```js
const LoggedOutStack = createStackNavigator();

export function loggedOutStack() {
  return (
    <LoggedOutStack.Navigator screenOptions={{ cardStyle: { backgroundColor: appColors.background } }}>
      <LoggedOutStack.Screen name="LandingPage" component={LandingPage} options={{ headerShown: false }} />
      <LoggedOutStack.Screen
        name="Register"
        component={Register}
        options={{ headerShown: false, cardStyleInterpolator: CardStyleInterpolators.forHorizontalIOS }}
      />
      <LoggedOutStack.Screen
        name="ChoosePreferences"
        component={ChoosePreferences}
        options={{ headerShown: false, cardStyleInterpolator: CardStyleInterpolators.forHorizontalIOS }}
      />
      <LoggedOutStack.Screen
        name="Login"
        component={Login}
        options={{ headerShown: false, cardStyleInterpolator: CardStyleInterpolators.forHorizontalIOS }}
      />
      <LoggedOutStack.Screen
        name="Overview"
        component={Overview}
        options={{ headerShown: false, cardStyleInterpolator: CardStyleInterpolators.forHorizontalIOS }}
      />
    </LoggedOutStack.Navigator>
  );
}
```
dieser dient zur einfachen Navigation zwischen den Screens

## logged in
Für den zweiten Flow nutzen wir einen Tab navigator der zwischen drei Stack navigators wechselt.
```js
const Tab = createBottomTabNavigator();

export function loggedInStack() {
  return (
    <Tab.Navigator tabBar={(props) => <OaaTabBar {...props} />}>
      <Tab.Screen name="OverviewStack" component={OverviewStackScreen} options={{ headerShown: false }} />
      <Tab.Screen name="SearchStack" component={SearchStackScreen} options={{ headerShown: false }} />
      <Tab.Screen name="ProfileStack" component={ProfileStackScreen} options={{ headerShown: false }} />
    </Tab.Navigator>
  );
}
```
Jeder Stack enthält wie zuvor der `loggedOutStack` mehrere einzelne Screens die sich im `/pages` Ordner befinden.

# Locales speichern von Daten

Wir nutzen den "expo-secure-store" um verschiedene Daten des Nutzers, wie das "userToken" oder die "userId" für das Profil des Nutzers in der Datenbank, lokal auf dem Gerät zu speichern. Dies ermöglicht, z.B. dass der Nutzer sich nicht nach dem schliesen der App jedesmal wieder neu anmelden muss.

# `App.tsx`
In der `App.tsx` Datei setzen wir Funktionen um die In allen Screens verfügbar sein sollten.
Einerseits setzen wir hier z.B. Push notifications und die Berechtigungen dafür auf.
Genauso kümmern wir uns darum ob Nutzer ein valides token gespeichert haben, sodass diese direkt eingelogged werden.
```js
useEffect(() => {
    // Fetches token from SecureStorage if available
    const getStorageToken = async () => {
      let userToken;
      let userId;
      try {
        userToken = await getItemAsync("userToken");
        userId = await getItemAsync("userId");
      } catch (e) {
        await deleteItemAsync("userToken");
        await deleteItemAsync("userId");
        dispatch({ type: "SIGN_OUT" });
      }
      dispatch({ type: "RESTORE_CREDENTIALS", token: userToken as string, id: userId as string });
    };

    getStorageToken();
  }, []);
```
abhängig davon wird dann Flow eins oder zwei angezeigt.
```js
if (!fontsLoaded) return null;
  return (
    <AuthContext.Provider value={authContext}>
      {/* @ts-ignore */}
      <IconComponentProvider IconComponent={MaterialCommunityIcons}>
        <StatusBar barStyle="dark-content" backgroundColor={appColors.background} />
        <SafeAreaProvider>
          <NavigationContainer>{state.userToken ? loggedInStack() : loggedOutStack()}</NavigationContainer>
        </SafeAreaProvider>
      </IconComponentProvider>
    </AuthContext.Provider>
  );
```

# Komponenten
Im `/components` Ordner befinden sich verschiedene von uns erstellte Komponenten.
Einerseits haben wir dort eigene Elemente, wie den `OaaButton` erstellt, sodass wir unser Design und verschiedene Funktionen einheitlich in allen pages umsetzen können.
Ausserdem haben wir große Teile von Screens in einzelne Komponenten gepackt.
Zum Beispiel für die Pages `CreateActivity` und `EditActivity`, da diese sich stark ähneln, aber dennoch separte Seiten darstellen.
Diese nutzen beide die `ModifyActivity` Komponente und geben dieser einfach mit, ob die Aktivität neu erstellt wird oder bereits existiert und die dazugehörigen Daten.

# Validierung 
Für die verschidenen Eingaben die nutzer in der App machen können müssen wir sicherstellen, dass diese auch valide sind. 
Zum Beispiel muss eine Email ein bestimmtes Format haben oder der Infotext einer Aktivität darf nur eine maximale Anzahl an Zeichen beinhalten.
Die Eingabe dieser Daten und deren Validierung lagern wir in die Datei `inputValidators.ts` um.
#### Bsp. Die Eingabe des Namens der Aktivität:
```js
// Name must be between 1 and 30 chars long
export const setNameInput = (
  input: string,
  data: ActivityType,
  setData: Dispatch<SetStateAction<ActivityType | undefined>>,
  validation: ActivityValidatorType,
  setValidation: Dispatch<SetStateAction<ActivityValidatorType>>
) => {
  if (input.length >= 1 && input.length <= 30 && !input.match(specialCharacterPattern)) {
    setData({ ...data, name: input });
    return setValidation({ ...validation, name: true });
  } else {
    return setValidation({ ...validation, name: false });
  }
};
```

Einer solchen Funktion geben wir immer `input`, `data`, wenn nötig `setData`, `validation` und `setValidation` mit.
`input` enthält die Eingabe der Nutzerin oder des Nutzers,

`data` ist das Datenobjekt des Accounts oder der Aktivität an dem etwas geändert werden soll,

`setData` eine Funktion mit der man dieses Datenobjkekt ändern kann,

`validation` ist ein Objekt, das für die verschiedenen Daten des Accounts oder der Aktivität die Information enthält ob diese valide ist oder nicht.
Bsp:
```js
export const createActivityValidatorTemplate: ActivityValidatorType = {
  name: undefined,
  location: true,
  maximum_participants: undefined,
  categories: false,
  information_text: true,
  date: true,
};
```

`setValidation` eine setter-Methodefür `validation`.


Je nachdem ob die Eingabe valide war werden die Daten und die `validation` gändert und zurückgegeben.
Durch die `validation` können darauf z.B. Fehler angezeigt werden.


<img src="https://github.com/mobileappdevhm23/app-app-37/assets/23060293/6d4df463-f081-4104-a053-3908d4288b00" alt="Fehler-screenshot" width="200"/>
