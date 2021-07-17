# API Info
These are the methods you can call from macros or your own module, if you so choose.

### AutoBlindRolls.makeSkillBlind()

```js
AutoBlindRolls.makeSkillBlind("ins")
```

Params: `skill` is a string that matches the abbreviation of the skill you'd like to check.

Returns: `true` if the user has selected to always roll the skill blindly, `false` if not.


***


### AutoBlindRolls.makeSaveBlind()

```js
AutoBlindRolls.makeSaveBlind()
```

Params: None

Returns: `true` if the user has selected to always roll non-death saves blindly, `false` if not.

Notes: The setting to roll saves blindly is not available yet as of v0.8.0 of this module. This method's presence is here so you can build support in ahead of its release.


***


### AutoBlindRolls.makeDeathSaveBlind()

```js
AutoBlindRolls.makeDeathSaveBlind()
```

Params: None

Returns: `true` if the user has selected to always roll death saves blindly, `false` if not.


***


### AutoBlindRolls.makeInitiativeBlind()

```js
AutoBlindRolls.makeInitiativeBlind()
```

Params: None

Returns: `true` if the user has selected to always roll initiative blindly, `false` if not.


***


### AutoBlindRolls.makeAttackBlind()

```js
AutoBlindRolls.makeAttackBlind()
```

Params: None

Returns: `true` if the user has selected to always roll attacks blindly, `false` if not.

Notes: The setting to roll attacks blindly is not available yet as of v0.8.0 of this module. This method's presence is here so you can build support in ahead of its release.