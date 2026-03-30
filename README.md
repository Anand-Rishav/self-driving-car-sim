# Self-Driving Car Simulator

A deep learning-powered self-driving car project leveraging computer vision and neural networks, designed to operate with a car simulator. The project features model training for end-to-end driving and an inference server to interface with the driving simulator.

## Table of Contents

- [Demo](#demo)
- [Repository Structure](#repository-structure)
- [Features](#features)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [Project Details](#project-details)
- [License](#license)

---

## Demo

You can watch a preview of the self-driving car in action (`demo.mp4`):

[Demo Video](https://github.com/Anand-Rishav/self-driving-car-sim/blob/main/demo.mp4)

---

## Repository Structure

```
├── Data/                # Collected driving data (images, logs, etc.)
├── Notebooks/           # Jupyter Notebooks for model building & experiments
├── Self_Driving_Car.ipynb # Main notebook for model training/analysis
├── drive.py             # Inference server to run the trained model in the simulator
├── model/               # Folder to save/load the trained model (.h5 file)
├── requirements.txt     # Python dependencies
├── simulator-windows-64/ # Simulator executable (Windows)
├── demo.mp4             # Example of trained model in action
├── LICENSE
└── README.md
```

---

## Features

- End-to-end deep learning-based steering prediction.
- Real-time image preprocessing for driving.
- Ready-to-use Flask/server setup for interaction with a car simulator.
- Example driving data and trained model support.

---

## Requirements

- Python 3.6 / 3.7 (recommended)
- Car simulator executable (provided for Windows in `simulator-windows-64/`)
- See `requirements.txt` for all dependencies.

---

## How to Run

### STEP 1: Clone the repository

```bash
git clone https://github.com/Anand-Rishav/self-driving-car-sim.git
cd self-driving-car-sim
```

### STEP 2: Create and activate a Python environment

**With conda (recommended):**
```bash
conda create -n sdcar python=3.7 -y
conda activate sdcar
```

**Or with venv (Python built-in):**
```bash
python -m venv sdcar
# On Windows
sdcar\Scripts\activate
# On macOS/Linux
source sdcar/bin/activate
```

### STEP 3: Install the requirements

```bash
pip install -r requirements.txt
```

### STEP 4: Download or train a model

- Option 1: Use the provided `Notebooks/Self_Driving_Car.ipynb` to train your own model. Save it as `model/model.h5`
- Option 2: Use a pre-trained model by placing it in the `model/` directory named `model.h5`.

### STEP 5: Start the car simulator

- Launch the simulator (for Windows: open the `simulator-windows-64/` folder and run the simulator executable).
- Select "Autonomous Mode" but **do not start driving** yet.

### STEP 6: Run the drive server

```bash
python drive.py
```

This will start a server on port `4567` waiting for a connection from the simulator. When both are connected, press "Start Driving" in the simulator.

---

## Project Details

- **drive.py**: Python server using Flask & SocketIO. Handles incoming telemetry, preprocesses images, runs the trained model, and sends back steering & throttle commands to the simulator.
- **Self_Driving_Car.ipynb**: Notebook for training the deep learning driving model using collected data and Keras.
- **Data/**: Folder for training/testing data.
- **model/model.h5**: Saved Keras model used for inference.
- **requirements.txt**: Required Python dependencies (OpenCV, Keras, Tensorflow, Flask, SocketIO, etc.).
- **simulator-windows-64/**: Windows simulator binary.

---

## License

MIT License. See [LICENSE](https://github.com/Anand-Rishav/self-driving-car-sim/blob/main/LICENSE) for details.

---

## Acknowledgments

- Inspired by Udacity's Self-Driving Car Nanodegree simulator workflow.
