Welcome to the FasterForgeForWindows wiki!

For a Demo and Walkthrough of the app, and what it can and cannot do please check out: Youtube Link 
For a Setup Guide please check out https://youtu.be/vg42cph9sS0

**PLEASE NOTE SETUP HAS CHANGED:** Since Immutable Passport the following is a minor change for the location of the Refresh Token needed to operate the app:
So in the process that's shown in the current/old setup video you're now instead looking for **https://auth.prod.prod.godsunchained.com/v1/signin**

In the preview/response section of the debugger once you select that call there should be a refresh  field and that's what you input

Current Capabilities:
- Select desired Quality level and automatically generate minimum necessary Forge Requests to achieve that Quality for the selected card from available lower Qualities owned
- Select and Forge any number up to all copies of any Plain card quickly
- (**Deprecated**)Simplified crafting menu to show available craftable cards, and automatically select necessary cards to forge in order to receive selected crafted card 

Current Limitations:
- Windows only
- Holding cards in multiple wallets will likely render app unusable or unreliable

Change Log:

Note(2/19/2024) - I will be attempting to include some functionality for more specifically help with forging complete collections of a particular shine at once to assist with the ToF Mythic Collection Raffle later this week if time permits.

2/19/2024
- Allow for selecting of multiple cards within one shine, instead of just 1 at a time
- Bug fixes
- Minor code optimization

9/10/2023
- Minor underlying updates
- Various bug fixes and stability improvements
- Added more logging and debugging capabilities in the case of errors
- Stay tuned for the web version!

4/23/2023
- Large refactor to support accounts with multiple wallets
- UI improvements for Forge+ screen
- Added Quantity selection to Forging to Shadow (In addition to existing Meteorite)
- Various bug fixes and stability improvements

4/16/2023
- Public Release

Potential Future Improvements:
- Filtering/Sorting on Forge page

- Quantity forging for Gold/Diamond Forging
- Psuedo-automatic forging across 2+ Qualities, ex: Select Gold desired shine, generates Meteorite forges, user signs, once reflected in inventory app automatically generates Shadow to Gold forge request without user intervention, for the user to sign. 

**Latest Version:**
[FasterForgeByApocalypseGU - Public v0.3.0.9.zip](https://github.com/ApocalypseGU/FasterForgeForWindows/files/14338431/FasterForgeByApocalypseGU.-.Public.v0.3.0.9.zip)

As a back up, **previous version** available here:
[FasterForgeByApocalypseGU_custom_v0.3.0.8.zip](https://github.com/ApocalypseGU/FasterForgeForWindows/files/12889936/FasterForgeByApocalypseGU_custom_v0.3.0.8.zip)

