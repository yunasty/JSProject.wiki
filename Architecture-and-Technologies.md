This project will be implemented with the following technologies:
* Javascript
  - handle interactions
  - handle logic for controlling the drum machine
* p5.js
  - handle sound playback
  - handle looping

File Structure:
* drumMachine.js
  - handle building the drum machine
* soundLoader.js
  - handle the importing of sounds files
  - initialize sounds as objects within p5.js
* sequencer.js
  - handle the patching of drum patterns
  - handle tempo
* transport.js
  - controls that will link to the sequencer for playing, stopping, or recording
* drumCell.js
  - responsible for an individual drum sound
  - plays sound when clicked
