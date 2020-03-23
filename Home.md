# Functions Overview

## Table of contents

- [Function interaction](#function-interaction)
- [Brief Overview](#brief-overview)
- [Reading text input](#reading-text-input)
- [changeText and changeColor](#changetext-and-changecolor)
- [changeValue function](#changevalue-function)
  - [Simple example](#simple-changevalue-example)
  - [Complex changeValue example](#complex-changevalue-example)
- [Miscellaneous functions](#miscellaneous-functions)
  - [passphraseEnableDisable](#passphraseenabledisable)
  - [openSecurity](#opensecurity)
  
## Function interaction

First and foremost - the same functions are defined in both pages, although both pages work a tad differently. I utilized a few important things that are necessary to get this working well..
* A global variable called ```pagePlatform``` - this is just at the top of the ```<script>``` block. The values of this can be ***iOS*** or ***AndroidWindows*** - they're both there, but one is commented out and invalid if it's the wrong page. 
* We utilize functions that are used when you take actions on the page. For example, when you go from a WPA2 network (where you can type in a Passphrase) - this needs to remove the passphrase in the generated profile, and it needs to DISABLE the passphrase input form so a user can't type one in accidentally. 

```html
<input class="form-check-input" type="radio" name="SecurityRadios" id="inputSecurityOpen" value="option1" onclick="openSecurity()" checked>
```

This is for the button called ```'inputSecurityOpen'```, and **onClick**, it calls the [openSecurity function](#opensecurity).
This function checks the ```pagePlatform``` variable, adjusts the profile at the bottom (it calls the [changeValue function](#changevalue-function)), then calls to disable the passphrase input (the [passphraseEnableDisable function](#passphraseenabledisable)). 

This is a great example of why this is done this way - it's better for a casual person who is not familiar with JavaScript to help with readability, and future changes. 

Essentially, it goes like this: 
1. User clicks on the button in the page for "WPA2"
This is handled by the below line: 
```html
<input class="form-check-input" type="radio" name="SecurityRadios" id="inputSecurityWPA2" value="option4" onclick="changeValue('outputSecurityType','WPA2PSK','aqua','outputEncryption','AES');passphraseEnableDisable('enable')">
```
2. This dictates when clicked, to send a [changeValue function](#changevalue-function) with the data needed to get the profile correct for WPA2 on this platform. 
3. This changeValue function has two more functions built-in - the [changeText and changeColor functions](#changetext-and-changecolor). These take the data given in the last step, and make the changes in the profile below. 
4. It then calls the [passphraseEnableDisable function](#passphraseenabledisable) with a value of 'enable', meaning the user is now using a security type that allows you to enter a passphrase - so it enables the form. 

The content is dictated (on the radio buttons 'onClick' events, which is passed to the appropriate JavaScript functions, to modify the profile at the bottom! 

## Brief Overview

[Back to top](#table-of-contents)

The input you enter into the fields (eg; SSID) or the buttons you tick, modify the default text in the "Generated Profile" at the bottom.
The profile at the bottom is held in a set of two elements:
```<pre>``` and ```<code>```. This keeps the pre-existing formatting needed.
The contents inside of it are a default one I exported from the respective platform (iOS, I exported an empty WiFi profile from Apple Configurator, and Windows I did an empty WiFi network). 

In order to decide what output is modified at the bottom, I decided to use some ```<span>``` elements to modify the text.
    There are spans (such as ```html<span id="outputSSID">Sample SSID</span>```that I identify with an ID - for example, **outputSSID**.
These are changed in real-time with some JavaScript functions that run in the browser. See below for more...

_**In brief, I use JavaScript and jQuery to have your browser define the profile at the bottom, based upon the buttons you click. **_

**This is because Wi-Fi SSIDs and Passphrases are obviously sensitive material - and I don't want it, and you don't want anyone else having it!**

## Reading text input

[Back to top](#table-of-contents)

Let's begin - and start with something required for nearly every wireless network..
The SSID name, and hopefully a pre-shared key / passphrase!

My goal was to gather this information, and parse it all locally within the browser.
I used jQuery because it simplifies the operations I'm doing. We have the below function that is responsible for gathering text input & moving it to the bottom.

- **inputText**

    ```javascript
      function inputText(input,targetElementId,optElementId=0) {
          $( input )
          .keyup(function(){
              var value = $( input ).val();
              changeText(value, targetElementId);
              changeColor('aqua',targetElementId);
              if (optElementId != 0) {
              changeText(value, optElementId);
              changeColor('aqua',optElementId);
              };
          });
      };
    ```

1. **inputText** can receive three parameters - input, targetElementId, and optElementId.
    optElementId is optional so it is set to a value of 0 by default. 
    1. The first one is the input (it identifies which form you are entering data into - *aka, is it the SSID, or the Passphrase?*).
    2. The second one is the destination element ID (where the data you enter is written to)
    3. The third one is the optional destination element ID (if it writes to the same field twice - the "**Display Name**" for iOS writes to both a "**outputDisplayName**" and "**bottomDisplayName**" span element at the bottom)

***There is a function called pageLoad, which you can send a parameter. Android and Windows convert what you type into hexadecimal characters as well, in real-time, so this will call the readHex and toHex functions.***

This is here purely to ensure that the data you enter into the forms fields goes to the right place, and enables the hexadecimal functionality for the Android/Windows platform. 

```javascript
      function pageLoad(platform) {
          if (platform == "iOS") {
              $(document).ready(function(){
                  inputText("#inputSSID","#outputSSID");
                  inputText("#inputPassphrase","#outputPassphrase");
                  inputText("#inputDisplayName","#outputDisplayName","#outputBottomDisplayName");
                });
              }
          else if (platform == "AndroidWindows") {
              $(document).ready(function(){
                  readHex();
                  inputText("#inputSSID","#outputSSID","#outputNetworkName");
                  inputText("#inputPassphrase","#outputPassphrase");
                });
          }
```

## changeText and changeColor

[Back to top](#table-of-contents)

I added these two functions simply to clean-up my code.

```javascript
      var changeColor = function(desiredColor,targetElementId) {
          $( targetElementId ).css('color', desiredColor);
      };

      var changeText = function (desiredValue,targetElementId) {
          $( targetElementId ).text( desiredValue );
      };
```

These can be called elsewhere in the page and by other functions.
You specify the desired text value, or color, and the desired element ID. This will adjust the element text properties (for text) and the element's css properties (aka, text color). 

We'll see these in the [changeValue function](#changevalue-function) next!

## changeValue function

[Back to top](#table-of-contents)

Next up, the radio buttons (to change Security, Hidden, Automatically Connect, etc).
By default, these fields are checked - and do nothing. However, clicking them calls an "onClick" action to call a specific function seen below called "changeValue"

The button's onClick call looks like this: 
```html
onclick="changeValue('outputSecurityType','WPA2PSK','aqua','outputEncryption','AES');passphraseEnableDisable('enable')"
```

This is a bit complicated one, but I break these down. NOTE - we also call the [passphraseEnableDisable function](#passphraseenabledisable), and pass through 'enable' as the parameter! 

This will make sense once we look at the function, which is here!
 
```javascript
      function changeValue(targetElementId,targetElementIdValue,color,optElementId=0,optElementIdValue=0) {
          var dest = document.getElementById(targetElementId);
          changeColor(color,dest);
          changeText(targetElementIdValue,dest);
          if (optElementIdValue != 0) {
            var optionalTarget = document.getElementById(optElementId);
            changeText(optElementIdValue,optionalTarget);
            changeColor(color,optionalTarget);};
      };
```

changeValue accepts (5) parameters - (3) of which are optional.

1. *targetElementId* - what is the span we want to edit in the bottom?
2. *targetElementIdValue* - what are we setting in the element with this ID?
3. *color* - do we want it to be the aqua color (aka, are we changing the default value) or do we want it to be white?

optional:

1. *optElementId* - is there a second element we need to modify? (eg; setting WPA / WPA2 also change the 'outputEncryption' span)
2. *optElementIdValue* - what are we putting into the second element identified above? (eg; we're putting outputEncryption, specified above, to 'AES')

optElementId and optElementIdValue are "0" by default. I have some basic checking to use them when needed.

***The optional parameters are used for Android and Windows mainly, but can be used for more if you wanted to adapt this to your own needs.***

### Simple changeValue example

[Back to top](#table-of-contents)

Example of a simple "**changeValue**" function call:
    When you select that 'Yes', it IS a 'Hidden' network, it would look like this:

```html
<input class="form-check-input" type="radio" name="hiddenRadios" id="inputHiddenYes" value="option2" onclick="changeValue('outputHidden','true','aqua')">
```

This calls: 

```html
onclick="changeValue('outputHidden','true','aqua')"
```

This sends the **changeValue** function the parameter of *outputHidden* , so that's the span we're modifying in the generated profile.
We set the value to *true*
Since we're modifying it, we set the color to **aqua**

- If we were setting it back to NOT be hidden, we would set the second parameter to *false* instead of *true*, and the color to *white*

### Complex changeValue example

[Back to top](#table-of-contents)

Example of a tad more complex "*changeValue*" function call..

When you select the button to use 'WPA'

```html
onclick="changeValue('outputSecurityType','WPAPSK','aqua','outputEncryption','AES')"
```

This sends a call to **changeValue** that tells us to:

1. Modify the ***outputSecurityType*** span and put the text **'WPAPSK'** in there with **aqua** text specified in parameter 3
2. Modify the ***outputEncryption*** span and put the text **'WPAPSK'** in there with the **aqua** text specified in parameter 3

So - these are the basics of changing value. the [changeValue function](#changevalue-function) is used for everything that isn't a text box!

## Miscellaneous functions

[Back to top](#table-of-contents)

Next up, the functions that are still important, but a bit more obscure as to what they do.

### passphraseEnableDisable

[Back to top](#table-of-contents)

```javascript
      function passphraseEnableDisable(EnableDisable) {
          var passphraseOutput = $( '#outputPassphrase' );
          var passphraseInput = $( '#inputPassphrase' );
          var disabledState = passphraseInput.is( ":disabled" );

          if (EnableDisable == 'disable') {
            passphraseInput.prop( "value", "").prop("disabled", true);
            passphraseOutput.prop ( "textContent", "");
            };

          if ((disabledState = true) & (EnableDisable == 'enable')) {
            passphraseInput.prop( "disabled", false);
            };
      }
```

This function's job is easy - if you call it (using something such as ```onclick="passphraseEnableDisable('enable')">```
It will simply set the element form for **inputPassphrase** to not be **disabled**.

If you use **disable**, it will clear the existing input, output, and then disable the element. However, I don't do this as I have an [openSecurity function](#opensecurity) (seen below) that also clears the fields at the bottom.  
There is some checking in here - the second if loop - to ensure that if you are on 'WPA' and you switch to 'WPA2' it doesn't clear your Input. AKA - to ensure it only enables it when going from "open" to a security method that requires a passphrase.

## openSecurity

[Back to top](#table-of-contents)

```javascript
        function openSecurity() {
          if (pagePlatform == "iOS")
          { 
            changeValue('outputSecurityType','None','white');
          }
          else if (pagePlatform == "AndroidWindows") {
            changeValue('outputSecurityType','open','white','outputEncryption','none');
          }
          passphraseEnableDisable('disable');
      }
```

By default, the "Open" security type is checked/selected. There is no need to use a Passphrase with this, so we have the passphrase form disabled by default. We also want to ensure there is not a password still present in the generated profile, so we clear the span's content at the bottom to ensure the profile is not rendered invalid. 

This function is called when you click on the radio button to not have a passphrase.
This called via the following html event: ```onclick="openSecurity()" ```

I would normally keep this as a single function, but this allows granularity if I want to change behavior.

1. When the button is clicked, it calls the [openSecurity function](#opensecurity). This will check the page's ```pagePlatform``` variable to determine if it is iOS or Android. 
2. If it is iOS or Android, it will call the [changeValue function](#changevalue-function).
For iOS, it only modifies the **outputSecurityType** span, sets the value to '*None*', and makes the text white (the color for default values). 
For Android and Windows, it calls the **outputSecurityType** span, sets the value to '**open**', sets the color to 'white, and also sets the **outputEncryption** span's value to 'none' 

3. It then calls the [passphraseEnableDisable function](#passphraseenabledisable), with the parameter of '**disable**' - which disables the input, and clears all of the input / output text.

Pardon if there are any glaringly obvious mistakes here - I'm not a web developer, but this was fun to make!
