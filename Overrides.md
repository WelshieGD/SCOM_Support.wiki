# Sealed Management Packs
Sealed management packs are read only; you cannot change any code or values within the sealed management pack. You can however change values that the developer has exposed as overrides but they need to be saved in an unsealed management pack.

# Default Management Pack
NEVER save any override to the Default Management Pack. 

From Kevin Holman - [link](https://kevinholman.com/2008/11/11/cleaning-up-the-default-mp/) - 
"The main problem with doing so…. is that we will build a dependency for this MP on any MP it references…. and therefore we wont ever be able to delete those management packs, until we clean this Default MP up, and start enforcing best practices."

# Overrides Management Pack
For each sealed management pack where you want to specify an override, you should have a partner unsealed management pack. Have a naming convention and stick to it e.g. For the sealed MP, create a partner unsealed MP with the suffix - Overrides 

Sealed MP = Windows Server 2016 and above Operating Systems (Monitoring) MP
Unsealed MP for overrides = Windows Server 2016 and above Operating Systems (Monitoring) - Overrides

# Use Description
When creating an override make sure to include a description.

![Overrides Description](https://github.com/WelshieGD/SCOM_Support/blob/main/OverridesDescription.png)

E.g.
* Date
* Who made the change
* The relevant Incident \ Service Request that generated the override request

