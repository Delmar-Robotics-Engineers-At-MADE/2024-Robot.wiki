# Toolkit

`Toolkit` is a utility class that contains only static methods. It does not contain any variables and is never instantiated. The purpose of Toolkit is to avoid reuse of commonly used methods and to make functional classes more readable.

Methods:

   `isInTolerance()`:
      Checks if the input is within tolerance range of the setpoint.

   `getFiducialID()`:
      Returns correct AprilTag ID for the alliance.

   `invert()`:
      Inverts booleans.

   `stickAugments()`:
      Applies deadband and negates a double from a stick input.

   `sout()`:
      Runs `InstantCommand` to print a string.

   `manageTriggers`:
      Returns yaw trigger values for use in `DriverCommandXboxController`.

   `convertCardinalDirections`:
      Calculates direction from POV hat and applies necessary augments. Credit to [@tails618](https://www.chiefdelphi.com/u/tails618/summary) and 8096.