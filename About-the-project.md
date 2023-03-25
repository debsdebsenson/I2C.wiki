# Brief project description

I2C is intended to provide a means of communicating via images by eye movement with the aid of a mobile terminal. For this purpose, a table-like structure is used in which, for example, 8 pictures are displayed on a screen. By maintaining the eye position on one of the screen pages, the 4 images on this page of the screen are selected and then redistributed on the screen. The process is repeated until the appropriate image is selected. I2C is intended as a communication interface for people who, for example, can neither speak nor read. The aim is also to provide a straightforward solution for the person creating these 'sessions'.

# Aim of the project

The main aim is to support accessibility in the field of communication and easy access to it. Visual communication via images can be used by a large proportion of people and is therefore an interesting starting point for making an easy-to-use offer in this area, which also reduces the amount of additional hardware required (only one mobile device is needed instead of a whole system of board and cameras). Thus, as a side effect, electronic waste is ideally avoided.

# This distinguishes this project from other approaches

There are different great other projects in this field. Google's "Look to speak", for example, is used to select sentences with the eyes, which are then read aloud. However, it uses written language and not pictures. There are also many projects that use additional hardware.

# Technical realisation

The frontend is to be written in the form of a Kivy app for common platforms (Android, iOS, Linux, Windows) using Python. OpenCV is used as a module for eye tracking, with the trained model shape_predictor_68_face_landmarks being used to identify all relevant points of the face. An algorithm is used to recognise the position of the eyes, even if, for example, only one eye can be captured by the camera. The Kivy module kivy.storage.jsonstore.JsonStore is used to store the data in a JSON file.

# Project status and plan (25.03.2023)

The part of the application called "Session" is currently under development. This should be completed by October (including tests, documentation, QA).
From October, the second part of the application is to be created. This includes the user interface and backend to create and manage the "sessions", as well as associated testing and documentation.  In addition, it will be verified that the app as a whole meets real requirements. In addition, we are considering implementing a voice input and output option for the selected images.

\*Session" means that a person can select different images with the help of eye tracking.
____
