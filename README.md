# ASL Detect
ASL Detect is a web application designed to predict hand gestures in American Sign Language (ASL). The entire workflow from dataset creation and model training to prediction takes place exclusively within the browser, with no data being transmitted externally.

## Key Features
- Generate dataset
- Training custom model
- Realtime detection
- Installable and offline mode
- Support two language, Indonesian and English
- Interactive visual chart

## Tech Stacks
- TensorFlow.js
- MediaPipe
- React
- Tailwind CSS
- Chart.js
- TypeScript

## How it Works
This project utilizes React to render the user interface on a website. During the dataset creation process, the MediaPipe Hand Landmark library is employed to track 21 hand coordinate points, which are then saved in CSV (Comma-Separated Value) format. This dataset is subsequently used for model training, a process that involves several configuration stages tailored to the user's preferences. These configurations are passed to the JavaScript environment, where the TensorFlow.js library is used to facilitate the training of a Multi-Layer Perceptron (MLP) model. Once successfully trained, the model can be stored in the browser's local storage and used for making predictions.

## How to Run in Local
1. Clone repository GitHub to local
```
git clone https://github.com/KevinWinardi/asldetect
```
2. Change current directory to the project
```
cd asldetect
```
3. Install dependecies and run project using npm
```
npm install
npm run dev
```
4. or using pnpm
```
pnpm install
pnpm run dev
```

## Live Website
https://asldetect.web.app
