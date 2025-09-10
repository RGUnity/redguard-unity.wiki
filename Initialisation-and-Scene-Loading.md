# Initialisation & Scene Loading 

## The "Systems" Prefab
At the heart is a prefab named "Systems", which has all the core classes  of the game. It is stored in the "/Resources" folder, meaning it can be accessed by simply calling `Resources.Load("Systems")`.

<img width="293" height="114" alt="Image" src="https://github.com/user-attachments/assets/283e2830-ded6-4c8d-91d7-22ddc0536f5a" />

Its most important classes are

- PathManager
- ConfigManager
- InputManager
- UIManager

Those are added as components on Awake:
`pathManager = gameObject.AddComponent<PathManager>();`

Their variables are static and meant to be globally accessible, for example when you want to get the Redguard directory: `Game.pathManager.GetRootFolder()`

## Bootstrapper

The `Bootstrapper` instantiates the Systems prefab as `DontDestroyOnLoad`:

```
public static class Bootstrapper
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    public static void Execute()
    {
        Object.DontDestroyOnLoad(Object.Instantiate(Resources.Load("Systems")));
    }
}
```

It gets called automatically before the start of the game, and does not require a reference in the scene. This means that the prefab will be spawned now matter what scene you are using as an entry point.


## Special Scenes
Beeing able to start from any scene is great because it simplifies testing in the editor.

To make this work, i also added a "Setup" screen that pops up anytime when there is no Redguard path configured. This is simply another scene, that gets loaded on top of the current one.

<img width="1009" height="506" alt="Image" src="https://github.com/user-attachments/assets/627c01dc-990e-4435-b072-6247fc216a3f" />

For builds, "Launcher" is meant to be the default scene on top of the scene list. This allows users to go either into the main game, or open the modelviewer.

<img width="1015" height="506" alt="Image" src="https://github.com/user-attachments/assets/2f11e7e4-c195-441b-b04f-bdda89a48df4" />
