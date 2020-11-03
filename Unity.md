# Unity

## MonoBehaviour

* **Start():** Runs once when the game begins, used to initialize script
* **Update():** Runs every frame.
* **Awake():** Runs before start.
* **OnEnable():** Runs when the script is enabled.
* **FixedUpdate():** Framerate-independent update, for physics.

## Debugging
```
void DebugExample() {
    // Prints messages to the unity console
    Debug.Log("This is a normal log message");
    Debug.LogWarning("This is warning message");
    Debug.LogError("This is an error message");

    // An easy way of passing arguments into debug statements.
    Debug.LogFormat("Current Time: {0}", Time.time);
    Debug.LogWarningFormat("Time Since Last Frame: {0}", Time.deltaTime)
    Debug.LogErrorFormat("Time Scale: {0}", Time.timeScale);
}
```