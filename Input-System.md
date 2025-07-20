Redguard Unity uses Unitys [Input System](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest) package. It uses project-wide actions to make action assignments easier. This means that a single Action Asset is defined in the project settings and can be accessed without an asset reference.

Actions are linked to code in the `Input Manager` like this:


`_moveAction = InputSystem.actions.FindAction("Move");`

Actions are then read in `Update()`.

