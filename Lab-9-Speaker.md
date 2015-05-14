# Objective
* Learn the timing control via the speaker example.

# Prerequisite
* Fundamentals of logic gates.
* Counter, Frequency divider.
* Logic modeling in Verilog HDL.

# Experiments
1. Please design an audio-data parallel-to-serial module to generate the speaker control signal with 40MHz system clock, 5MHz bit clock and (5/32) MHz stereo sampling clock.
    1. Design a general frequency divider to generate the required frequencies for speaker clock.
    2. Design a stereo signal parallel-to-serial processor to generate the speaker control signals. Please use verilog simulation waveform to verify your control signal.
2. Speaker control
    1. Please produce the buzzer sounds of **Do**, **Re**, and **Mi** by pressing buttons (S1,S2,S3) respectively. When you press down the button, the speaker produces corresponding frequency sound. When you release the switch, the speaker stops the sound.
    2. Please control the volumn of the sound by pressing button (S4) as increase and (S5) and decrease the volumn. Please also quantize the audio dynamic range as 16 levels and show the current sound level in the 14-segment display.