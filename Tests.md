# Introduction
This page will mainly be used to describe unit tests for software development. Unit test can improve the quality and stability of code by ensuring that every unit in the software works as expected.
The following files were written to perform these tests on individual modules of the code:
* TestMain.cpp
* TestTurret.cpp
* TestServos.cpp

# Test Plan
This project calls on the monitoring function of the camera and the rotation function of servos. Therefore, we have to test against the detection function of the camera and the rotation function of servos.
## Test Objective
To test whether the Servos, Turret, Camera and Detector classes function correctly.
## Testing environment
Operating system: Ubuntu
Programming language: C++
Build tool: CMAKE
Testing framework: Google Test
## Test method:
### TestMain.cpp
(1) VideoCaptureTest

Test Step:
* Create a Camera object and set the resolution to 640x480.
* Call the getVideoCapture method of the Camera object to obtain the VideoCapture object.
* Check whether the returned VideoCapture object has been opened.
* Release the VideoCapture object.

Expected results: 
* The returned VideoCapture object has been opened.

(2) DetectionTest

Test Step:
* Create a Camera object and set the resolution to 640x480.
* Call the getVideoCapture method of the Camera object to obtain the VideoCapture object.
* Create a Turret object and set the servo pins to 23, 24, 25, change the position to (0,0), and move the servo.
* Create a Detector object and set the model file path, confidence, non-maximum suppression threshold, VideoCapture object, and Turret object.
* Call the detect method of the Detector object to check whether there are any objects present.
* Check whether the number of detected objects is greater than 0.
* Release the VideoCapture and Turret objects.

Expected results: 
* The expected result is that the number of detected objects is greater than 0.

### TestTurret.cpp
(1) testChangePosition

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Call the changePosition method with arguments 10 and 20

Expected results: 
* The pitch and yaw values of the Turret object have been updated to 10 and 20 respectively.

(2) testMovePitch

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Set the pitch value of the Turret object to 0
* Call the movePitch method with argument 1

Expected results: 
* The pitch value of the Turret object has been updated to 1.

(3) testMoveYaw

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Set the yaw value of the Turret object to 0
* Call the moveYaw method with argument 20

Expected results: 
* The yaw value of the Turret object has been updated to 20.

(4) testShoot

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Call the shoot method

Expected results:
* Expect the Turret_GPIO to be low for 500ms
* Expect the shootingLed_GPIO to be high for 500ms.

(5) testExplore

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Set the pitch value of the Turret object to 0
* Call the explore method

Expected results:
* Expect the pitch value of the Turret object to change according to the dir value.

(6) testTurretTerminate

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Call the turretTerminate method

Expected results:
* Expect the Turret_GPIO to be high.

(7) testClamp

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Create a float variable val with a value of 10
* Create a float variable min with a value of 0
* Create a float variable max with a value of 5
* Call the clamp method with arguments val, min, and max

Expected results:
* Verify that the returned value is 5.

(8) testResetTime 

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Call the resetTime method

Expected results:
* Expect the start_exploring_time variable of the Turret object to be updated with the current time.

(9) testRelease

Test Step:
* Create a new Turret object with GPIO pins 23, 24, and 25
* Call the release method

Expected results:
* Expect all GPIOs of the Turret object to be set to high.

### TestServos.cpp
1. Test Case:

(1) Test case 1: Default constructor
* Test if Servos object is created successfully without any errors

(2) Test case 2: Servo initialization
* Initialize Servos object with minimum PWM, maximum PWM, minimum angle, and maximum angle
* Assert that minimum and maximum PWM values are set correctly
* Assert that minimum and maximum angle values are set correctly

(3) Test case 3: Mapping of angle to PWM value
* Initialize Servos object with minimum PWM, maximum PWM, minimum angle, and maximum angle
* Test mapping of minimum angle to minimum PWM value
* Test mapping of maximum angle to maximum PWM value
* Test mapping of angle in between minimum and maximum angles

(4) Test case 4: Moving servo to given angle
* Initialize Servos object with minimum PWM, maximum PWM, minimum angle, and maximum angle
* Test moving servo to minimum angle
* Test moving servo to maximum angle
* Test moving servo to angle in between minimum and maximum angles

2. Preconditions:
The Raspberry Pi must be properly connected to a servo motor.

3. Test Data:
MIN_PWM: 1000.0f
MAX_PWM: 2000.0f
MIN_ANGLE: -90.0f
MAX_ANGLE: 90.0f

4. Expected Results:
Test case 1: The Servos object is created without any errors.
Test case 2: The minimum and maximum PWM values are set correctly. The minimum and maximum angle values are set correctly.
Test case 3: The mapping of angle to PWM value is correct.
Test case 4: The servo moves to the correct angle.

# Test Result
* TestMain.cpp

![](https://github.com/Ernestoflores27/Garden_Defender/blob/main/assets/TestMain.png)

Passed with a 100% success rate.
* TestTurret.cpp

![](https://github.com/Ernestoflores27/Garden_Defender/blob/main/assets/TestTurret.png)

Passed with a 100% success rate.
* TestServos.cpp

![](https://github.com/Ernestoflores27/Garden_Defender/blob/main/assets/TestServos.png)

Passed with a 100% success rate.
# Field tests 
The field tests in the outdoor test have been described in detail in other sections, inside the video on the homepage. Two images are posted below from testing automatic and manual mode monitoring indoors：

![](https://github.com/Ernestoflores27/Garden_Defender/blob/main/assets/ManualMode.jpg)
![](https://github.com/Ernestoflores27/Garden_Defender/blob/main/assets/AutoMode.jpg)



