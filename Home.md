# Notes for the visual tracking experimental branch  

We use js-objectdetect (https://github.com/mtschirs/js-objectdetect) Javascript in browser image tracker that needs an OpenCV cascade classifier.

### Training a classifier for new images 
http://coding-robin.de/2013/07/22/train-your-own-opencv-haar-classifier.html

interesting tips in this tutorial/experience feedback : http://www.trevorsherrard.com/Haar_training.html
in particular, they suggest to use a cloud server to train in 20 minutes instead of hours.
also, a nice visual proof of the progression at each stage (in this case it needed 14 stages to correctly works): http://www.trevorsherrard.com/HaarEvolution.jpg

The official doc: http://docs.opencv.org/2.4/doc/user_guide/ug_traincascade.html?highlight=cascade%2520classifier%2520training

Another tutorial using a DigitalOcean Droplet
http://computer-vision-talks.com/cloud-haartaining/

But the merge stage tool is broken, so we use this Python script instead:
https://github.com/wulfebw/mergevec
http://answers.opencv.org/question/6586/up-to-date-version-of-mergeveccpp/

Also, it is maybe not useful to generate "artificial data vectors" (what the perl script is doing?)
http://answers.opencv.org/question/55879/opencv-mergevec-haartraining-issues/

http://www.embedded-vision.com/platinum-members/bdti/embedded-vision-training/documents/pages/OpenCVVMwareImage

We got an prompt "Train dataset for temp stage can not be filled. Branch training terminated" but it is not an error, it is apparently a message saying that it can not improve on the training, and we should train it with less stages: 
http://answers.opencv.org/question/58168/traincascade-train-dataset-for-temp-stage-can-not/

### Converting the OpenCv training cascade file (new format) to JStracking / ObjectDetect format 

https://gist.github.com/RichardsonWilliam/1596a81a254221d50c88 