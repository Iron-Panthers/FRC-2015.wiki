# Lidar : public PIDSource
This class will be in charge of communicating directly with the LIDAR Lite sensor which will be connected to the roboRIO by I2C.

* `public Lidar(I2C::Port port, uint8_t address)`
* `public double getDistance()`
* `public virtual double PIDGet()`
    - will return the value of getDistance()
* `public virtual ~Lidar()`



