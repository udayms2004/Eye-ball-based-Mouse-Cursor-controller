# Eye Mouse Controller

## Overview
The Eye Mouse Controller is an innovative application that allows users to control their computer mouse using eye movements. This project leverages computer vision techniques to track eye positions and translate them into mouse cursor movements, providing an alternative input method for users with mobility impairments.

## Installation Instructions
To set up the Eye Mouse Controller, follow these steps:

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/eye-mouse-controller.git
   cd eye-mouse-controller
   ```

2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Ensure that you have the `shape_predictor_68_face_landmarks.dat` file located in the `assets` folder. This file is crucial for the facial landmark detection functionality.

## Usage
To run the Eye Mouse Controller application, execute the following command in your terminal:
```
python eye_mouse_controller.py
```

Make sure your webcam is connected and functioning properly, as the application requires video input to track eye movements.

## Contributing
Contributions are welcome! If you have suggestions for improvements or new features, please open an issue or submit a pull request.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.