
# Sturfee UI Theme

Starting SDK 2.2 onwards, SturfeeVPS SDK provides UI theme as part of SDK that enables setting a set of colors (that follows a theme) to UI elements and also allows changing the language of UI related text 

## Theme Asset

Sturfee UI theme asset can be found at SturfeeVPS/Resources/Config 

![ThemeAsset](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/SturfeeTheme/ThemeAsset.png)

Property name | Functionality
---|---
Primary Color| Primary Color for UI elements used in SDK
Primary Color Highlight | Highlight Color for primary UI element that can be used for buttons, toggles, etc
Secondary Color | Secondary Color for UI elements used in SDK
Secondary Color Highlight | Highlight Color for secondary UI element that can be used for buttons, toggles, etc
Foreground Color | Selected color for UI elements like Buttons, Toggles, etc
Background Color | Disabled color for UI elements like Buttons, Toggles, etc
Locale | Language to be set for text-related UI elements

---


## Applying Sturfee Theme on Images
You can apply Sturfee theme to an Image Component by simply adding the component `UIStyle` to the gameobject containing the Image component

![Image Theme](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/SturfeeTheme/Image+Theme.png)
Property name | Functionality
---|---
Name | Name of the color from Sturfee Theme asset. Can be one of the below<br/>`PrimaryColor`<br/>`PrimaryColorHighlight`<br/>`SecondaryColor`<br/>`SecondaryColorHighlight`<br/>`ForegroundColor`<br/>`BackgroundColor`<br/>
Alpha | Transparency of Image

## Applying Sturfee Theme on Buttons,Toggles, etc
Applying Sturfee theme to buttons. toggles,etc has the same approach as that of applying theme to Image component. However the Name field of `UIStyle` can be used as follows

![Button Theme](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/SturfeeTheme/Button+Theme.png)

Name | Functionality
---|---
ButtonColor | Sets properties of button as <br/> Normal Color --> `BackgroundColor` <br/> Highlight Color --> `PrimaryColorHighlight`<br/> Pressed Color --> `ForegroundColor`<br/> Disabled Color -->`BackgroundColor`<br/> Selected Color --> `PrimaryColorHighlight`
ButtonColorAltSecondary | Sets properties of button as <br/> Normal Color --> `BackgroundColor` <br/> Highlight Color --> `SecondaryColorHighlight`<br/> Pressed Color --> `ForegroundColor`<br/> Disabled Color -->`BackgroundColor`<br/> Selected Color --> `SecondaryColorHighlight`
PrimaryButtonColor | Sets properties of button as <br/> Normal Color --> `PrimaryColor` <br/> Highlight Color --> `PrimaryColorHighlight`<br/> Pressed Color --> `PrimaryColor`<br/> Disabled Color -->`BackgroundColor`<br/> Selected Color --> `PrimaryColor`
SecondaryButtonColor | Sets properties of button as <br/> Normal Color --> `SecondaryColor` <br/> Highlight Color --> `SecondaryColorHighlight`<br/> Pressed Color --> `SecondaryColor`<br/> Disabled Color -->`BackgroundColor`<br/> Selected Color --> `SecondaryColorHighlight`

---

## Setting Language of UI Elements 

Sturfee Theme also allows to set a local language for your UI elements by simply adding a string resource file in your local language. 

### Steps to add a new language
1. Create a duplicate of file `Sturfee.StringResources.en-US` located at SturfeeVPS/Resources/Config
2. Rename the file's locale to the locale of your language. For example, if you want to add Japanese as a new language your locale would be `ja-JP` and your filename would be `Sturfee.StringResources.ja-JP` 
3. Open the file and edit the `values` part of xml in your language
4. After you are done editing the file, close the file and select `SturfeeTheme` and set `Locale` field to the locale you have set in step 2

### Using Localized text on UI Elements

After creating your string resource file for your local language, you can simply attach the script `LocalizedText` to a Text( or TextMeshPro) component
If your Text has no Id then you can create a new ID and add that Id in StringResources file created above and set its value to the value you want for that text in your local language

![Localized Text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/SturfeeTheme/Text.png)


        