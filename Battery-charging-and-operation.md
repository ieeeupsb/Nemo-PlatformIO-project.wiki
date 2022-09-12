# LiPo battery primer
NEMO uses a LiPo (Lithium Polymer) battery as it's energy source (Lion Power brand).
LiPo batteries are composed by multiple individual cells with a nominal (default) voltage of 3.7V. In our battery's case, it's a 3S (3 cells in Series). That means its total nominal voltage is 3*3.7 = 11.1V.
However, the battery won't operate at that voltage at all times. Each cell cannot be discharged below 3.0V, or exceed 4.2V or else it might suffer damage or become unoperational (or sometimes explode).
The battery has a main output, as well as a 4-pin connector. The 4-pin connector allows access to each cell individually, so we can check all of their voltages. The charger uses this information to balance all the cells.

# Operation and storage voltages
The maximum allowed voltage is 3*4.2 = 12.6V.
The minimum voltage is 9V, but a safety margin must be maintained. Usually, the H-bridge motor driver will stop working correctly at voltages too far below 12V. When in doubt, always check with a multimeter or battery checker.

# Charging the battery
The battery must be charged with a proper balance charger. We are currently using an iMax B6 balance charger.<br>
1 - Place the wires in the main output holes of the charger. **Always respect the color coding!**.<br>
2 - Connect the battery's 4-pin connector into the charger.<br>
3 - Place one alligator clip into the battery's XT-60 connection and make sure it is the correct one, properly color coded.<br>
4 - Secure the clip, and do not forget to use the protection around the metal contacts.<br>
5 - Repeat the process for the other clip, and make sure they do not come into contact at any time.<br>
6 - Plug the charger in and Select LIPO battery.<br>
7 - Select BALANCE CHARGE. Then, set the charging current to no more than 4.2A. Set the voltage to 11.1V(3S).<br>
8 - Hold the start button and confirm the charging if R and S match.<br>
9 - **ALWAYS** be present while the battery is charging. **DO NOT** leave it unattended. **DO NOT** charge over 12.6V.<br>
When in doubt, refer to the charger's manual.<br>
This video contains more useful information about charging LiPos: https://www.youtube.com/watch?v=-cIsV4tqimc&ab_channel=CrazyHobbies<br>

# Storing the battery
TBC...
TODO