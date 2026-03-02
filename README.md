# CS-350-Module-8-Thermostat-Project
# Deonte Tate

# During testing and demonstration of the thermostat system, the video successfully showed multiple operational states, including blinking red, solid red, and blinking blue LED behavior. 
# However, the solid blue state was not clearly demonstrated. The solid blue condition occurs when the thermostat is set to cool and the current temperature is equal to or below the setpoint, 
# indicating that cooling is no longer actively required. Although this functionality was implemented in code through conditional logic within the updateLights() method, the demonstration did not include a scenario where the
# room temperature dropped sufficiently to trigger this condition. As a result, the video evidence did not fully represent all expected system behaviors even though the logic existed within the program.

# Additionally, feedback noted that the heating LED continued blinking while the displayed temperature was higher than the heat setpoint, which indicates incorrect operational behavior 
# during the demonstration. According to the system design, heating should only pulse when the temperature is below the setpoint and remain solid otherwise. This issue was likely caused by timing between sensor readings, display updates, and LED refresh intervals rather than incorrect state machine transitions. 
# The state machine itself functioned correctly, but the demonstration highlighted the importance of synchronizing sensor updates and visual indicators to ensure accurate real-time feedback. 
# Future testing would include controlled adjustment of the setpoint and verification pauses to clearly show transitions into both solid heating and solid cooling states, ensuring all required behaviors are visibly validated.
