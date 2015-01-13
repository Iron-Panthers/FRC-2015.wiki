# Action<T>
- This class contains a callback function to some function of the robot. It also contains cost, should we want the robot to incorporate some artificial intelligence in autonomous.

- `private const std::function<T> callback`
  - This stores a call to a some other function in our robot. If that function is a member function, i.e. located in a class, std::bind is used to bind an object to this function.

- `public const int cost`
  - This stores the relative cost it takes to execute this action.
  - Left at zero if cost is not used (in teleop Actions).
  - In autonomous, lower cost Actions are preferred.

- `public Action(std::function<T> func, int cost = 0)`
  - `param func`: takes the callback function and stores it in `callback`.
  - `param cost`: defaulted to zero if it is a teleop `Action`, cost is chosen relatively otherwise. Assign this to `this->cost`.

- `public void run() const`
  - Precondition: `callback `is initialized.
  - This invokes a function call on `callback`.