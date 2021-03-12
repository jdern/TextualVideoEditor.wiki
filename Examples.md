# Here are some example of video scripts

## Logo example

`# Initialisation, create a 720p video and define default font`

`TargetSize 720p`

`Font "Arial" 80 "white" "transparent" "white" 0`


`# Load input demo video, name it C_start`

`Load C_start "Demofiles/1.mp4"`


`# Apply Logo effect, name the resulting video C_Video `

`Logo C_Video C_start "Demofiles/logo.png" 10 0.8 (right,bottom) 0`


`# Creating final resulting video file from C_Video in 24 fps and x264 (mp4)`

`Create C_Video "Examples/Logo.mp4" 24 libx264`


## Text effects demo

`# Initialisation`

`TargetSize 720p`

`Font "Arial" 80 "white" "transparent" "white" 0`


`# Clip de départ`

`Load C1 "Demofiles/1.mp4"`

`Load C2 "Demofiles/2.mp4"`

`Load C3 "Demofiles/3.mp4"`

`Load C4 "Demofiles/4.mp4"`


`# Title effects on each video`

`TextVortex C1 C1 "TextVortex Effect" center 2 5`

`TextCascade C2 C2 "TextCascade Effect" center 2 5`

`TextArrive C3 C3 "TextArrive Effect" center 2 5`

`TextVortexout C4 C4 "TextVortexout Effect" center 2 5`


`# Merge all clips into C_Video`

`Merge C_Video C1 C2 C3 C4`


`# Creating video`

`Create C_Video "Examples/Text effects.mp4" 24 libx264`
