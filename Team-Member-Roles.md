
# Sioryn Willett - 43926200

I was responsible for developing the game engine, network stack, and game model. That included building a board agnostic and role agnostic core that is capable of dynamically fitting to its capabilities. eg if a screen, keypad or uart shell are available they can all be used as a controller for the console and their associated callbacks are queued and processed in a thread safe manner. I designed, and implemented the ad hoc bluetooth networking protocol, it is resilient against disconnections, and devices can dynamically switch between different roles and states. Additionally I implemented the underlying game mechanics (combat, fleeing, damage, etc.)

# Ibtisam Aslam - 46476470

Responsibilities included creating a controller for the ui along with the ui screens themselves. Following that, I set the keypad matrix to allow for inputs to affect the ui, and then configured the game controller such that the keypad would directly affect it.


# Emily Good - 47453311

I was responsible for developing the base board and the web dashboard. I built the dashboard to listen for HTTP requests, receive JSON data, update HTML tables in real time, and forward the data to a database. I modified the ultrasonic sensor library from Practical 3 to support two sensors and added a command-line interface for users to read sensor values. I also designed and built a custom enclosure to position the ultrasonic sensors correctly for gameplay. Additionally, I implemented a file system interface, enabling users to start and stop logging sensor data to files via shell commands. Communication between the base node and the PC was established using Wi-Fi, sockets, and UART.