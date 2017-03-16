# Lab Assignment 8:
# Question:
Write a TensorFlow program for the following Task. 
1. Implement SoftMax Classification for Image Dataset that is not covered in class. Report accuracy,  
2. Visualizations(Tensor Board): training and testing both.
# Screenshot:
## Image Data Set into MNIST Data Set:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/image_to_mnist.png)
## Training Data Set:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/training.png)
## Testing Data Set:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/testing.png)
## Tensor Board:
![](vhttps://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/train_cross_entropy.png)
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/histogram.png)
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/train_distribution.png)
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/train_graph.png)
# Question:
Develop a Cardboard App that is relevant to your own project360 Video Viewer with an additional feature such as

a.Spatial audio

b.Head tracking

c.User input event handling

d.Game
# Screenshot:
## Video Application:
Data - Climate Change 360 video related to project

<img src="https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/video.png" height=500>

## Treasure Hunt:
For additional Feature, treasure hunt application is implemented.

<img src="https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/treasure-hunt2.png" height=500>
<img src="https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-8/documentation/treasure-hunt1.png" height=500>

## Spatial Audio:
@Override
  public void onPause() {

    gvrAudioEngine.pause();
    super.onPause();

  }

  @Override
  public void onResume() {

    super.onResume();
    gvrAudioEngine.resume();

  }

  @Override
  public void onRendererShutdown() {

    Log.i(TAG, "onRendererShutdown");

  }
  @Override
  public void onSurfaceChanged(int width, int height) {

    Log.i(TAG, "onSurfaceChanged");

  }
new Thread(
            new Runnable() {

              @Override
              public void run() {
                // Start spatial audio playback of OBJECT_SOUND_FILE at the model position. The
                // returned sourceId handle is stored and allows for repositioning the sound object
                // whenever the cube position changes.
                gvrAudioEngine.preloadSoundFile(OBJECT_SOUND_FILE);
                sourceId = gvrAudioEngine.createSoundObject(OBJECT_SOUND_FILE);
                gvrAudioEngine.setSoundObjectPosition(
                    sourceId, modelPosition[0], modelPosition[1], modelPosition[2]);
                gvrAudioEngine.playSound(sourceId, true /* looped playback */);
                // Preload an unspatialized sound to be played on a successful trigger on the cube.
                gvrAudioEngine.preloadSoundFile(SUCCESS_SOUND_FILE);
              }

            })
        .start();

## Head Tracking:
@Override
  public void onNewFrame(HeadTransform headTransform) {

    setCubeRotation();

    // Build the camera matrix and apply it to the ModelView.
    Matrix.setLookAtM(camera, 0, 0.0f, 0.0f, CAMERA_Z, 0.0f, 0.0f, 0.0f, 0.0f, 1.0f, 0.0f);

    headTransform.getHeadView(headView, 0);

    // Update the 3d audio engine with the most recent head rotation.
    headTransform.getQuaternion(headRotation, 0);
    gvrAudioEngine.setHeadRotation(
        headRotation[0], headRotation[1], headRotation[2], headRotation[3]);
    // Regular update call to GVR audio engine.
    gvrAudioEngine.update();

    checkGLError("onReadyToDraw");

  }

## User Input Handling:
private boolean isLookingAtObject() {

    // Convert object space to camera space. Use the headView from onNewFrame.
    Matrix.multiplyMM(modelView, 0, headView, 0, modelCube, 0);
    Matrix.multiplyMV(tempPosition, 0, modelView, 0, POS_MATRIX_MULTIPLY_VEC, 0);

    float pitch = (float) Math.atan2(tempPosition[1], -tempPosition[2]);
    float yaw = (float) Math.atan2(tempPosition[0], -tempPosition[2]);

    return Math.abs(pitch) < PITCH_LIMIT && Math.abs(yaw) < YAW_LIMIT;

  }
