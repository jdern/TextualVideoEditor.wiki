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
