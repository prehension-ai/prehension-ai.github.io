---
title: Recording Data
nav_order: 3
version: 0.2.x
---

# Recording Data

You're now officially ready to start recording some data! From the top menu bar, choose Prehension > Record Data. You may be asked if you want to save the scene you're currently in, and then you'll be taken to the Prehension Data Recording Scene.

When you select Prehension > Record Data your config should be automatically popped in to the inspector. If it's not, you can find it in `Assets/PrehensionData`. It should also be automatically added to the relevant field in the Prehension Data Recorder object - if it's not, you can drag it in.

The config has two major components: *gestures*, and *samples*. 

*Gestures* are the movement classes that your model will learn to recognize. Think 'swipe left', 'swipe right', 'stop', 'push', or 'peace sign'.

*Samples* are the individual recording instances you make for each Gesture. Each Gesture can (and should) have multiple samples attached to it - the more you provide, the better idea the model will have of what exactly you want (and don't want) to recognize.

To create a Gesture, simply click on the '+' icon in the config inspector. Give it a name to identify what sort of gesture it is.

![Adding a Gesture](../addgesture.png)

To create samples for that gesture, click on the '+' attached to the samples box inside the relevant gesture.

![Adding a sample](../addsample.png)

Both gestures and samples can also be marked as active (default) or inactive - at training time this indicates whether or not you want them to be part of the training data and generated model.

You'll need to create all the samples you wanted to record *before* entering the recording process. 5 samples per gesture is usually a good place to start.

![A completed (for now!) config](../completeconfig.png)

For every config, you'll need to include a 'Null' gesture - this is the gesture that the model will detect when you're not doing anything. After you add it, scroll down to the bottom of the config and mark it as such.

![Null gesture selection](../nullgestureselection.png)

Once you've got your config set up, press play in the recording scene. Once the scene loads you should see a panel with buttons for each of the gestures you created in your config.

<div class="callout" markdown="1">
<p class="callout-title">Mac Only</p>
Since live preview from within Unity's Editor doesn't work on Mac, you'll instead see a few menu options under Prehension:

![Mac Specific Data Recording Options](./macspecificrecording.png)

Simply hit 'Build and Run Data Recording App' to build the DataRecording Scene to your headset. Record your data with the same steps as follows, and then when you're done hit 'Import Samples From Device'.
</div>

**Quick tip**: There's currently a small bug that stops the hand selection rays from working correctly unless your hands are visible to the tracking cameras when you fire up the scene. Just make sure to hold them in front of you when you press play!

![Choosing a gesture to record samples for](../recordgesture.jpg)

From there, you can select (via point and pinch) the gesture and sample you want to record data for:

![Recording a sample](../recordsample.jpg)

Select a sample, and then click 'Record Data' in the bottom right corner. You'll see a countdown, and then the plugin will capture your hand movement. Once it's done recording you can see the movement played back to you. If you don't like it, you can record again and it will be overwritten. Generally the best samples should contain only the gesture of interest, and little extraneous movement besides.

<div class="callout callout-important" markdown="1">
<p class="callout-title">Important</p>
Hand position is recorded with respect to your head, both during sample recording and at runtime.
</div>

'Null' samples should include a variety of movements - some moving, some more still, different hand poses, etc. Your choice of what sorts of samples to include here is extremely impactful - for more info on recording null samples correctly, see [Model Tuning](./ModelTuning.md).

Once you're happy with your recordings, quit the scene and return to the Inspector view of the Prehension config.

<div class="callout" markdown="1">
<p class="callout-title">Mac Only</p>
If you recorded in-headset, now is the time to hit **Prehension > Import Samples From Device** to grab the samples you recorded and include them in your project. This workflow has the additional benefit of ensuring interoperability with Windows machines.
</div>

At the bottom of the inspector are 3 buttons, 2 of which are relevant for us right now. The first thing you'll need to do is upload your gesture samples to the database. This should be pretty quick, maybe a few seconds. Note that you'll need to do this every time you record new samples.

![Sync gestures to database](../syncgesturesbutton.png)

The next and most important step is to generate the model itself.

![Generate model](../generatemodelbutton.png)

This process will take significantly longer, in the realm of 15-20 minutes depending on how many samples you uploaded. You should get a progress bar in the Unity background task monitor, and once it completes you should have two new model files in Assets/StreamingAssets (dev and release). If the progress bar stays at 0 for a while when you start training, that's likely just the GPUs spinning up on the server. Don't worry, they'll get there!

To hook the model outputs into your application code, it's now time to [subscribe to gesture recognition hooks](./SubscribingToGestureRecognitionHooks.md).
