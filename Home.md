# Android Fragment lifecycle

Sharing a basic code, but that can be very useful for those who are learning. Besides, it's always good to remember because, sometimes, the solutions to more complex problems are found in the most basic things.

Despite being an email app, the content of the data, as can be seen from the images, has a very musical theme full of references. Relating studies/work to something you like can make these tasks much more enjoyable!

The experiment is a simple app simulating a data-modified email app where there are two screens. The first has an email list created in a Fragment. The second is a second Fragment that opens when clicking on one of the emails in the list. The entire lifecycle of the Fragment is captured by logging when navigating to the details screen and then back to the main screen. This lifecycle can be well explored when debugging the code.

![image](https://github.com/DiegoLinks/basic-android-fragment-lifecycle/assets/36086232/31e1c956-f306-4e2c-82b5-cfb84cd7cc86)

About the code:
- The methods of each part of the cycle were called, adding log with the respective messages in each one of them. When going through each phase, the message is displayed in the log as shown in the image.
- Glide was used to load the images and make the round cutout.
- The simplest possible implementation of Jetpack Navigation was used to navigate between Fragments, in a single activity concept.
- A basic color setting has been implemented so that the app supports dark mode.
- Text and space dimensions have been standardized in a centralized file.

In addition, a very personalized content was added. The screen with the list of emails was inspired by Gmail.

An important note, as described this project aims to review and share basic knowledge, the recommendation to start a new project would be to use Jetpack Compose and not XML.