# Emotion Finder and Interaction Assistant (Raspberry Pi)

A computer vision project that finds a face on camera, tells whether the person looks happy or sad, and is designed to run on a Raspberry Pi as an assistant that responds to the person's mood.

I collected my own face data, trained the model and tested it live on camera.

![Project folder with the dataset, trained model, test script and source videos](images/project-files.jpg)

## What it does

- Finds the face in a live camera image
- Classifies the expression as **Happy** or **Sad**
- Shows a box, the label and a confidence percentage on screen
- Provides the emotion result that the assistant uses to interact with the person

## My own dataset

I recorded happy and sad videos of my own face, then turned them into cropped face images sorted into one folder per emotion.

![Folder of face images collected for the sad class](images/own-face-dataset.jpg)

## Training results

Both models were trained with TensorFlow and Keras.

| Run | Epochs | Final training accuracy | Final validation accuracy |
|---|---|---|---|
| First run | 10 | 97.19% | Not measured |
| Second run, with more data | 20 | 99.08% | 98.97% |

![Second training run with validation accuracy](images/training-run-2-validation.jpg)

![First training run](images/training-run-1.jpg)

## Live camera test

![Live emotion detector drawing a box around the face with a label and confidence](images/live-emotion-detection.jpg)

The detector finds the face and labels it in real time. This early test was in low light with a neutral face, and the model leaned towards "Happy" at 73.62%. It shows why a neutral class and more varied lighting are the next improvements.

## How it works

```mermaid
flowchart LR
    A[Camera] --> B[Find face]
    B --> C[Crop and resize]
    C --> D[Trained model]
    D --> E[Happy or Sad with confidence]
    E --> F[Assistant response]
```

## Project files

| File | Purpose |
|---|---|
| `dataset/` | Face images, one folder per emotion |
| `train_model.py` | Trains the model |
| `test_model.py` | Tests the model |
| `emotion_model.h5` | Trained model |

The code, model and face images are not published in this repository. The face images are personal data.

## Tools

Python, TensorFlow, Keras, camera-based face detection and Raspberry Pi.

## Limitations and next steps

- It recognises only two emotions
- Much of the data comes from one person, so accuracy on other people and in different lighting may be lower than the validation score
- Next: add more people, more lighting conditions, a neutral class and more emotions

## Author

Hithesh S Gowda, Electrical and Electronics Engineering, RRCE Bengaluru
