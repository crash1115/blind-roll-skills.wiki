ABR utilizes Settings to store information about what types of rolls users want to force to roll blindly. "Supporting" ABR means that you use this info in addition to other logic in order to help determine if your module needs make a roll blind. The API methods provided below are simply shortcuts for checking ABR's settings to further that goal. They return `true`/`false` depending on whether or not the roll should be made blindly (`true` means make blind, `false` means do not make blind). Here's what you gotta do to get it working.

### 1. Figure out where to put the code
ABR supports (or will support in the very near future) forcing the following things to be made blindly:
* Skill checks
* Initiative rolls
* Death saves
* Attack rolls (coming soon)
* Saving throws (coming soon)

If your module overrides default dnd5e roll functionality in any of these areas, you'll need to add a bit of code to wherever it is that you determine whether or not any of these kinds of rolls should be made blindly or not. I can't tell you where that is, but if you wrote the code you're modifying, I'd guess you can figure it out.

Wherever this ends up being, you will need to have access to certain information about the roll at the time you're checking if you need to force the roll to be blinded. For example, for skills, you'll need to have the skill's id (the 3 letter abbreviation like "acr"). You can learn more about what you need for each thing in the API Info section below.

### 2. Check to make sure ABR is active
Once you figure out where you need to make changes, you'll need to ensure that Automatic Blind Rolls is installed and enabled:
```js
if(game.modules.get("blind-roll-skills")?.active){
  // DO STUFF
}
```

Including this logic means that even if the user doesn't have ABR installed or activated, it won't be throwing errors trying to do things it can't.

### 3. Leverage ABR's API
After that logic is in place, we can add the check for the corresponding type of roll. In our example here, we're looking at a skill check. Assuming you have some variable already established called `skillId`:
```js
if(game.modules.get("blind-roll-skills")?.active){
  let forceRollBlind = AutoBlindRolls.makeSkillBlind(skillId);
}

```

### 4. Finish up
How you use the return from the API call to Automatic Blind Rolls will vary based on where this logic is actually occurring, so again, I can't really tell you exactly what to do here. It might look something like this, if the data you're working with is called `myRollData`:


```js
if(game.modules.get("blind-roll-skills")?.active){
  let forceRollBlind = AutoBlindRolls.makeSkillBlind(skillId);
  myRollData.blind = forceRollBlind || /*some other logic goes here*/;
} else {
  myRollData.blind = /*some other logic goes here*/;
}

// ... Do more things with myRollData ... 
```

### 5. Let Me Know!
If you let me know that you've added support, I can add your module to the appropriate compatibility list so people are aware.