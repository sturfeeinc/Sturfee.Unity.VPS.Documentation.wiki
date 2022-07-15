# Locale 

## Setting Language of UI Elements 

Sturfee Theme also allows to set a local language for your UI elements by simply adding a string resource file in your local language. 

### Steps to add a new language
1. Create a duplicate of file `Sturfee.StringResources.en-US` located at SturfeeVPS/Resources/Strings
2. Rename the file's locale to the locale of your language. For example, if you want to add Japanese as a new language your locale would be `ja-JP` and your filename would be `Sturfee.StringResources.ja-JP` 
(Note : SDK 3.0.0 onwards `Sturfee.StringResources.ja-JP` is already included in the SDK)
3. Open the file and edit the `values` part of xml in your language
4. After you are done editing the file, close the file and select `SturfeeTheme` at Assets/SturfeeVPS/Resources/Config and set `Locale` field to the locale you have set in step 2

   ![Locale](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/SturfeeTheme/Locale.png)

### Using Localized text on UI Elements

After creating your string resource file for your local language, you can simply attach the script `LocalizedText` to a Text( or TextMeshPro) component
If your Text has no Id then you can create a new ID and add that Id in StringResources file created above and set its value to the value you want for that text in your local language

![Localized Text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/SturfeeTheme/Text.png)