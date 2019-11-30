# Getting Started
## Setup
First and foremost, install the **free** [PUN2 package](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) from the Unity Asset Store. Import all the scripts and assets it asks you to. It should prompt you with a "PUN Setup Wizard", asking you to provide an email address or 'AppId'.

![PUN Setup Wizard](https://doc.photonengine.com/Docs/img/image003.png)

Go ahead and enter your email address; this will register you to the Photon services and you should receive an email confirming this. For testing purposes, it isn't necessary to further your account details or add a password, however, if you wish to use PUN outside of testing, I would recommend completing your account creation.

## Creating a Lobby
### Photon Server Settings
Once you've finished importing the PUN plugin, you should be able to find a 'PhotonServerSettings' asset. This is used to configure a lot of the settings that your implementation of PUN will use, for example in the `ConnectUsingSettings` method. I set the 'FixedRegion' property to `eu` as this will always be the closest region to me. Also change the 'PUN Logging' to `Full`, as this will enable us to see everything that is happening behind the scenes in the Console Log.

### Lobby Scene
If you haven't already, create a new scene - call it something suitable, such as 'Lobby'. Create a C# script called 'LobbyManager', and attach this to an empty GameObject called 'Lobby Manager'. Double click on the script you've just created to edit it. First of all, let's started by adding some namespaces which we will use later:
```c#
using UnityEngine;
using UnityEngine.UI;
using Photon.Pun;
using Photon.Realtime;
```
We will also need to inherit our class from the `MonoBehaviourPunCallbacks`, instead of Unity's `MonoBehaviour`. This is because PUN exposes some crucial methods, through this class, making it very easy to do many things.
```c#
public class LobbyManager : MonoBehaviourPunCallbacks
```