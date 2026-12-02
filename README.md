# About this P&P Machine
* Automated Surface Mount Device (SMD) Pick and Place (P&P) machine.
* We, the authors, share equal rights to this project and repository. This code is licensed under GPL v3.0, and any work done using this code must credit the authors.
* Authors: Gokulnath A R & Chandrakumar

<p align="center">
  <img src="images/machine-front.jpg" alt="Front view of the SMD pick and place machine" width="700">
</p>

# Description
* This project is an open-source SMD pick and place machine: an alternative approach that minimises the cost of a P&P machine and can be customised to the user's needs.
* We used Arduino and Raspberry Pi for this project in order to keep it truly open source.
* We used Python (Raspberry Pi) and Arduino C++ for the code.

# Photos

<table>
  <tr>
    <td align="center" width="50%">
      <a href="images/machine-front.jpg"><img src="images/machine-front.jpg" alt="Front view" width="100%"></a><br>
      <b>Front view</b><br>
      Gantry with belt-driven X axis on a linear rail. Raspberry Pi, Arduino and relay module are mounted on the front of the base.
    </td>
    <td align="center" width="50%">
      <a href="images/machine-top.jpg"><img src="images/machine-top.jpg" alt="Top view" width="100%"></a><br>
      <b>Top view</b><br>
      X-axis stepper motor, Y-axis rails, camera with LED ring light on the bed, and the PCB area marked out with green alignment tape.
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="images/pick-head.jpg"><img src="images/pick-head.jpg" alt="Pick and place head" width="100%"></a><br>
      <b>Pick and place head</b><br>
      Belt-driven Z axis on a linear rail, a small stepper motor to rotate the part, and a vacuum nozzle fed by the pneumatic line.
    </td>
    <td align="center" width="50%">
      <a href="images/placed-components.jpg"><img src="images/placed-components.jpg" alt="Placed components" width="100%"></a><br>
      <b>Placement result</b><br>
      Test placement on a printed layout: three 1 kΩ (102) resistors and three SMD LEDs placed by the machine.
    </td>
  </tr>
</table>

# Mechanical details
* This code should work with any stepper motor.
* The code is written for a Cartesian (linear-drive) gantry. It does not support H-bot, CoreXY or similar mechanisms, but you can customise it if you want to.
* Connect the Raspberry Pi and the Arduino with a USB cable for this code to work. The code expects the Arduino on `/dev/ttyUSB0`; change it in `final.py` if your board shows up on a different port.

# Necessary libraries for the Raspberry Pi
* Raspbian OS
* Python 2.7 (`final.py` uses Python 2 syntax and will not run on Python 3)
* OpenCV 3.3.0 (`cv2`)
* `openpyxl`
* `picamera` (provides `PiCamera` and `PiRGBArray`)
* `RPi.GPIO`
* `pyserial`
* `imutils`
* `numpy`

# Running the program
In the Raspberry Pi terminal, go to the `RPI` folder and type the following:
```bash
source ~/.profile
workon cv          # switch to the OpenCV virtual environment you created
python final.py <centroid_file.xlsx> <pickup_file.xlsx>
```
Example with the sample files in this repository:
```bash
python final.py XYRS.xlsx pickup.xlsx
```
Run it from inside the `RPI` folder: `final.py` reads `opencv.txt` and imports the recognition modules from the current directory.

# Customizing the program
* Add your own component recognition files (Python modules) in the same folder as `final.py`.
* Then add the module name, without `.py`, on a new line in `opencv.txt`.
* Directions for creating your own file are given in `resistor.py`.
