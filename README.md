# Javelin Eyes
Makes your Javelin keyboard feel alive

## Features
- Animated eyes
- Animates smoothly between 11 different emotions
- It blinks!
- Falls asleep when it gets bored (~8 min idle)
- Makes your keyboard conscious (not true, would be cool though)
- Reacts to your typing
- Per layer on/off toggle
- Reduces battery life by >75% on pair half, about 1-2 months battery life with my use

## Demo
https://github.com/user-attachments/assets/6a42049c-24ef-4ba9-aa01-9d01e890cc48

> Note ignore the dots below the letters, it is due to an old firmware bug

## Installation guide for Jarne/Jarne Blade
This needs to be installed on both the main and the pair half.
### Pair/right half
Turn off the main half and plug the pair in.
In the script editor, replace all the current code with [pair.javelin-script](pair.javelin-script)

### Main/left half
In the layout editor
`Global -> User Scripts -> New`
Then copy and paste [main.javelin-script](main.javelin-script) into the new script

Then go to
`Global -> Scripts -> init`
Add this line
```cpp
startTimer(EYE_TIMER_ID, 1000, 1, @manageEyeEmotions);
```

Now in
`Global -> User Scripts -> Button Overrides`
Look for the function named pressScanCodeButton and add this line to the bottom of that function
```cpp
onKeyPressForEmotion(scanCode);
```
It should look something like this:

```cpp
func pressScanCodeButton(buttonIndex, modifiers, scanCode, isModifier) {
  if (isInPressAll()) {
    if(isModifier) return;
    if(!isModifierKey(scanCode) || (wasSteno24 && buttonIndex == 24)) {
      return;
    }
  }

  // When rapidly pressing a pair of keys, where the first includes shift,
  // and the second one doesn't, the second can easily end up with the shift
  // version unintentionally. This is especially evident with symbols, so
  // release it here if the last key has shift, but the new key doesn't.
  if (isScanCodePressed(lastPressScanCode) && !isModifierKey(scanCode)) {
    if ((lastPressModifiers & MODIFIER_SHIFT) && (modifiers & MODIFIER_SHIFT) == 0) {
      // Makes it possible to tap "+=" quickly.
      releaseScanCode(lastPressScanCode);
      releaseScanCode(SC_L_SHIFT);
    }
  }

  var displayNeedsUpdate = 0;
  if (wordCaps) {
    if (isWordCapsKey(scanCode)) {
      if (!isScanCodePressed(SC_L_SHIFT)) {
        pressScanCode(SC_L_SHIFT);
        wordPressActivatedShift = 1;
      }
    } else if(!isWordCapsContinuingKey(scanCode, modifiers)) {
      wordCaps = 0;
      displayNeedsUpdate = 1;
    }
  }

  pressScanCode(scanCode);

  if (!isModifier) {
    lastPressScanCode = scanCode;
    lastPressModifiers = modifiers;
    lastScanCodePressed = scanCode | ((modifiers & MODIFIER_SHIFT) ? KEY_SHIFT : 0);
  }
 
  if (displayNeedsUpdate || isModifierKey(scanCode)) {
    updateDisplay();
  }

  onKeyPressForEmotion(scanCode);
}

```
