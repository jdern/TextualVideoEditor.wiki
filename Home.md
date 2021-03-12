# Welcome to the TextualVideoEditor wiki!
Textual Video Editor is a Python program that accept some input script to manipulate video. Video can be cut, joined, modified. You can add some subtitle, some titles, some effets, add some sounds, some noise, some pictures, some animation, some logo, or generate some frames.

The language is very basic. Instructions are starting by a keyword (list below) and some parameters separated by spaces. Some parameters are mandatory (they are at the beginning of the instruction just after keyword) and some other are optional, they are at the end of the instruction. Blank lines are considered as comments. Textual comments are strating with #.
Arguments can have several types like text, time, color, boolean, position as described in the following description. For some instructions, some parameters are optional, they are in parenthesis in the following description.

## INITIALISATION OF SCRIPT
* `TargetSize width height (fps)`

Defines the output video size (width, height)

* `TargetSize resolution (fps)`

Idem, resolution can be 480p/SD/720p/HDR/1080p/HD/2160p/UHD/4320p

* `SetPath path`

Defines the path for all file names used in the script

* `Font font fontsize color bgcolor stroke_color stroke_width`

Define font properties to use next in the script

* `Thread number`

Indicate the number of threads to use for video compression


* `ClearAll`

Close all video clip, used to generate several videos with one script


* `FinishHere`

Indicate to stop the script here.

## ARGUMENT TYPES

* “Text”: Can be used for text, file names, names. Can include return with \n like in "this is a new line in the\nmiddle of a string"


* Position: Can be like (“top”,”left”) or (0,0)


* Time: Can be a value in seconds or a time code hh:mm:ss or clipduration (meaning that it will be replaced by the clip duration) 


* Boolean: Can be True or False


* Color: Can be a color name like “black” or (R,G,B) like (0,255,0)

## BASIC FUNCTIONS
* `Load destination filename (start) (end)`

Load a video from a file, associate it with a name, keep from start to end

* `Subtitle destination srt_file`

Add subtitle from an srt file to an existing video that is also the destination

* `BeginAt dest source time`

Create a new video from source stored in dest and starting at time

* `EndAt dest source time`

Create a new video from source stored in dest and ending at time

* `Subclip dest source start (end)`

Store in dest the cropped source video from time start to end

* `Margin dest source size color opacity`

Add a margin with size thickness, in color and with opacity (0-1)

* `Scale dest source scale`

Scale the source element from a scale factor between 0 to 1

* `Position dest source position`

Put the source element at given coordinates/position

* `Crop dest source x1 y1 x2 y2`

Crop the source element to the rectangle (x1, y1, x2, y2)


* `Rotate dest source angle`

Rotate the source element of angle


* `Image dest sourcefilename duration scale`

Load an image scaled (0-1) and create a clip of a given duration


* `ImageSequence dest sourcepattern duration`

Create a video clip from a series of picture matching a pattern like “Seq*.png” with a duration for each picture.

## AUDIO FUNCTIONS

* `AudioLoad dest sourcefile`

Load an audio file from sourcefile and name it dest


* `Volume dest source volume`

Change the volume of a source audio from a volume scaling factor


* `AudioNormalize dest source`

Normalize the volume of source audio clip


* `AudioSave destfile source`

Save audio to destfile from source video clip


* `VideoSetAudio dest source audio`

Set source’s audio to audio and name it dest


* `AudioFromFrequency dest leftfreq rightfreq duration`

Generate an audio clip with given frequencies and for a given duration


* `AudioDelayRepeat dest source delay repeat decay`

Create an audio clip from source, delayed, repeat it (0-x) and decay


* `AudioLoop dest source duration`

Create an audio clip from source that loops for a given duration


* `Speak dest language slow text`

Generate audio speech from text of given language, slow (Boolean)


* `AddMusic dest source audiofile volume`

Add some background music from audiofile at given volume to source clip


* `VideoAddSound dest source audiofile volume start`

Add some sound to source clip from audiofile at volume and time start


## EFFECTS FUNCTIONS

* `MirrorX dest source`

Mirror source video clip in X direction and name it dest


* `MirrorY dest source`

Mirror source video clip in Y direction and name it dest


* `EffectLumContrast dest source luminosity contrast thr`

Change source luminosity (-255 to +255) with given contrast and threshold


* `EffectPainting dest source saturation black`

Do a painting effect to source clip with given saturation and black


* `EffectBW dest source color`

Do a black and white effect on source and color it with color


* `EffectFadein dest source1 source2 duration color`

Do a fade in effect between souce1 clip and source2 with effect duration 


* `EffectFadeout dest source1 source2 duration color`

Do a fade out effect between souce1 clip and source2 with effect duration 


* `EffectCrossFadein dest source1 source2 duration`

Do a cross fade effect between source1 and source2 with a given duration


* `EffectClipFreeze dest source start duration`

Do a freezing picture effect on source clip at start time for duration


* `EffectClipInvertColors dest source start duration`

Do a color inversion on source clip at time start for duration


* `EffectClipSpeedX dest source factor start duration`

Change speed of source clip at time start for a given duration

* `ZoomOn dest source factor (start) (duration) (position)`

Zoom on a specific zone (center defined by _position_) of a factor _factor_ from _source_ clip that start at _start_ and for a duration _duration_. If start is ommited start will be 0, if duration is omitted duration will be the duration of the clip, if position is omitted, position will be the center of the video. Duration could be a string "clipduration" this will be replace by source clip duration.

## OTHER EFFECT FUNCTIONS


* `EffectClipRotate dest source start duration angle`

Do a rotation animation at time start for duration with angle steps


* `EffectClipRotateScale dest source bgcolor`

Do an effect at the end of the clip that rotate and reduce with bgcolor


* `EffectCrossFadeout dest source1 source2 duration`

Do a cross fade effect between source1 and source2 with a given duration


* `EffectGammaCorr dest source correction`

Do a gamma correction (float) on source and name it dest


* `EffectColorCorrect dest source colorscale`

Correct color of source clip with a given colorscale (R,G,B) factors


* `VideoSideBySide dest source start source start source start…`

Display all videos at the same time with a possible delay (start)


* `EffectThreshold dest source threshold`

Create a video from source with a threshold effect


* `EffectShake dest source bgpicture start duration`

Shake effect from source starting at start for duration with bgpicture 

`EffectZoomZone dest picture x1 y1 x2 y2 dur1 dur2 color keep`

Zoom dynamically in a picture on a zone for dur1 and stay for dur2 with a background color and keep (Boolean) previous zoom coordinates for 
start

`ReducingCircle dest source text start duration`

Create an effect at start of source for duration with a closing circle and text

`Logo dest source sourcepic duration scale position (start)`

Put a logo on source from sourcepic at position, start time and scale

`NoiseClip dest duration`

Create a noisy video of a given duration

`PictureInPicture dest source invideo title`

Create a picture in picture effect from source and invideo with a title

`ImageSequenceZoomin dest sourcepicpattern durationeach`

Like ImageSequence but with a zoom in effect in addition

`ImageSequenceZoomout dest sourcepicpattern durationeach`

Like ImageSequenceZoomin but with a zoom out effect

`ColorClip dest color duration`

Create a clip of uniform color for a given duration



## TEXT FUNCTIONS

`Text dest source text duration position (start) (rotate)`

Put a _text_ on _source_ at _position_ and _start_ for _duration_ and with _rotate_ angle

`TextBg dest source text duration position bgcolor (start) (rotate)`

Same than Text but with a background color

`TextBgBottomSlide dest source text duration position bgcolor`

Create a text effect sliding from right to left

`TextTypewriter destination source text position start duration`

Create a typewritter effect with sound

`TextVortex dest source text position start duration`

Create a text vortext effect, same parameters with different effects for TextVortexout, TextCascade, TextArrive.

`TextCountDown dest source start duration position`

Create a text count down effect

`TextCount dest1 source start end duration position`

Create a text counting effect

`TextTimeCode dest source prefix start end position`

Create a time code effect on the video



## FINAL VIDEO CREATION FUNCTIONS

`AllTogether dest source1 text1 source2 text2…`

Put all video in a same screen with title for each

`Merge dest source1 source2 source3…`

Merge all video in input (source1 to n) and call it dest. Videos are joined

`MergeAll dest`

Merge all named video into one named dest

`Create source outfile (fps) (codec)`

Create the final video file from _source_ to _outfile_ with _fps_ and _codec_
