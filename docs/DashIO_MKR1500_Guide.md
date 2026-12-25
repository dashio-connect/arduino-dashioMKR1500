<h1 id="toc_0">Dash IoT Guide (Arduino MKR NB 1500)</h1>

**14 July 2026**

This guide demonstrates how to an Arduino MKR NB 1500 to the **Dash** app using the Arduino or PlatformIO IDE and the **DashIO** Adruino library. It also shows how to load user controls (widgets) into your mobile device to monitor and control an IoT device.

<h2 id="toc_1">Getting Started</h2>

For the big picture on <strong>Dash</strong>, take a look at our website: <a href="https://dashio.io">dashio.io</a>

For the Dash arduino library: <a href="https://github.com/dashio-connect/arduino-dashioMKR1500">github.com/dashio-connect/arduino-dashioMKR1500</a>

<h2 id="toc_2">Requirements</h2>

The **Dash** server is used to enable communication between the MKR NB 1500 and you mobile phone or tablet, so you will need **Dash** <a href="https://dashio.io/account-subscriptions">subscription.</a>

Grab an Arduino MKR NB 1500 board, Arduino IDE and follow this guide.

You will need to install the <strong>Dash IoT</strong> app on your mobile phone or tablet.

You will all need a mobile SIM card that is suitable for communicating through LTE Cat M1/NB1.

<h2 id="toc_3">Install</h2>

<h3 id="toc_4">Arduino IDE</h3>

You will need to add the **DashioMKR1500** library into your project.  It is included in the Arduino IDE Library manager. Search the library manager for the library titled "DashioMKR1500" and install. The Arduino IDE may also ask you to install the following libraries (dependencies). Please make sure they are all installed from the Arduino IDE Library Manager.

- **Dashio** is the core messageing library used to manage messages.
- **MKRNB** is required for LTE connectivity.
- **MQTT** by Joël Gähwiler is required for MQTT messaging.

<h3 id="toc_5">PlatformIO</h3>

Using **Dash** with the **PlatformIO** IDE is easy.

1. Install the **Dash** library into your project. The easiest way to do this is to download the <a href="https://github.com/dashio-connect/arduino-dashio">**arduino-dashio**</a> library  into the ***lib*** directory of your project.
2. Install the libraries listed above using the PlatformIO **Libraries** manager.
3. Edit the ***platformio.ini*** file for you project by adding ```lib_ldf_mode = deep``` to enable all the required files to be found and also add ```monitor_speed = 115200``` to set the required serial monitor speed.

Your finished ***platformio.ini*** file should look something like this:

```
[env:mkrnb1500]
platform = atmelsam
board = mkrnb1500
framework = arduino
lib_deps = 
	arduino-libraries/MKRNB@^1.5.1
	256dpi/MQTT@^2.5.1
lib_ldf_mode = deep
monitor_speed = 115200
```

<h2 id="toc_6">Guide</h2>

<h3 id="toc_7">MQTT Over LTE Basics</h3>

<p>Lets start with a simple MQTT connection.</p>

```
#include <DashioMKR1500.h>

#define DEVICE_TYPE "SAMD LTE"
#define DEVICE_NAME "ArdyWardy"

// MQTT
#define MQTT_USER      "yourMQTTuserName"
#define MQTT_PASSWORD  "yourMQTTpassword"

DashDevice dashDevice(DEVICE_TYPE);
DashMQTT mqtt_con(&dashDevice, true, true);
DashLTE lte(true);

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
    
    Serial.begin(115200);
    delay(2000);

    dashDevice.name = DEVICE_NAME;

    mqtt_con.setup(MQTT_USER, MQTT_PASSWORD);

    lte.attachConnection(&mqtt_con);
    lte.begin();
}

void loop() {
    digitalWrite(LED_BUILTIN, lte.cellConnected);

    lte.run();
}
```

This is about the fewest number of lines of code necessary to get talking to the <strong>Dash</strong> app. There is a lot happening under the hood to make this work. After the <code>#include &quot; DashioMKR1500.h&quot;</code> we create a device with the <em>device_type</em> as its only attribute. We also create a MQTT connection, with the newly created device being an attribute to the connection. The second attribute of the MQTT connection enables a push notification to be sent to your mobile phone when the IoT device reboots (Dash MQTT broker only). The final attribute enables the received and transmitted messages to be printed to the serial monitor.

An LTE (Cat M1/NB1) connection object is created with ```DashLTE lte(true);```, where the attribute enables printing messages to the serial monitor. 

In the <code>setup()</code> function we set the built in LED to be used to show the connection status of the LTE connection, start the serial monitor and assign the device name to the ```dashDevice``` object. 

At this point in the code you can also assign your own deviceID with ```dashDevice.setup("yourDeviceID")```. However, if you don't set the deivceID, the IMEI from the LTE modem will be assigned to the deviceID.

The dash MQTT connection is then setup with a username and password. Make sure you enter your username and password correctly where they are defined at the top of the code example.

We then attach the MQTT connection to the ```lte``` object with <code>lte.attachConnection(&amp;mqtt_con);</code>. This enables the <code>lte</code> object to manage the MQTT connection from here on in.

Finally, we start the ```lte``` connection <code>lte.begin()</code>.

This device is discoverable by the <strong>Dash</strong> app. 

Setup the Arduino IDE serial monitor to 115200 baud and run the above code. Then run the <strong>Dash</strong> app on your mobile device and you will see connection &quot;WHO&quot; messages on the Arduino serial monitor as the Dash app detects and communicates with your IoT device.

Lets add Dial control messages that are sent to the <strong>Dash</strong> app every second. To do this we create a new task to provide a 1 second time tick and then send a Dial value message from the loop every second.

```
// This example uses an Arduino MKR NB 1500 board

#include <DashioMKR1500.h>

#define DEVICE_TYPE "SAMD LTE"
#define DEVICE_NAME "ArdyWardy"

// MQTT
#define MQTT_USER      "yourMQTTuserName"
#define MQTT_PASSWORD  "yourMQTTpassword"

DashDevice dashDevice(DEVICE_TYPE);
DashMQTT mqtt_con(&dashDevice, true, true);
DashLTE lte(true);

auto timer = timer_create_default();
bool oneSecond = false; // Set by hardware timer every second.

// Timer Interrupt
static bool onTimerCallback(void *argument) {
    oneSecond = true;
    return true; // to repeat the timer action - false to stop
}

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
    
    Serial.begin(115200);
    delay(2000);

    dashDevice.name = DEVICE_NAME;

    mqtt_con.setup(MQTT_USER, MQTT_PASSWORD);

    lte.attachConnection(&mqtt_con);
    lte.begin();

    timer.every(1000, onTimerCallback); // 1000ms
}

void loop() {
    digitalWrite(LED_BUILTIN, lte.cellConnected);

    timer.tick();
    lte.run();

    if (oneSecond) { // Tasks to occur every second
        oneSecond = false;
        mqtt_con.sendMessage(dashDevice.getDialMessage("D01", int(random(0, 100))));
    }
}
```

The line <code>dashDevice.getDialMessage(&quot;D01&quot;, int(random(0, 100)))</code> creates the message with two parameters. The first parameter is the <em>control_ID</em> which identifies the specific Dial control in the <strong>Dash</strong> app and the second parameter is simply the Dial value.

Once again, run the above code and the <strong>Dash</strong> app. This time, a new &quot;DIAL&quot; messages will be seen on the serial monitor every second.

The next step is to show the Dial values from the messages on a control on the <strong>Dash</strong> app.

In the <strong>Dash</strong> app, tap the <img src="https://dashio.io/wp-content/uploads/2026/07/iot_many_blue_44.png" width="20"> <strong>All Devices</strong> button, followed by the <img src="https://dashio.io/wp-content/uploads/2021/07/magnifying_glass_44_blue.png" width="20"> <strong>Find New Device</strong> button. Then select the <strong>My Devices on Dash</strong> option to show a list of new IoT devices on the **Dash** server. Your IoT device should be shown in the list. Select your device and from the next popup menu choose to <strong>Create Device View</strong>. This will create an empty Device View for your new IoT deivce. You can now add controls to the Device View:

<h3 id="toc_8">Adding Controls to Dash App</h3>

Once you have discovered your IoT device in the **Dash** app and have a **Device View** available for editing, you can add controls to the **Device View**:

<ul>
<li><strong>Start Editing</strong>: Tap the <img src="https://dashio.io/wp-content/uploads/2021/07/pencil_44_blue.png" width="20"> <strong>Edit</strong> button (it not already in editing mode).</li>
<li><strong>Add Dial Control</strong>: Tap the <img src="https://dashio.io/wp-content/uploads/2021/07/add_44_blue.png" width="20"> <strong>Add Control</strong> button and select the Dial control from the list.</li>
<li><strong>Edit Controls</strong>: Tap the Dial control to select it. The <img src="https://dashio.io/wp-content/uploads/2021/07/spanner_44_button.png" width="20"> <strong>Control Settings Menu</strong> button will appear in the middle of the Control. The Control can then be dragged and resized (pinch). Tapping the <img src="https://dashio.io/wp-content/uploads/2021/07/spanner_44_button.png" width="20"> button allows you to edit the Control settings where you can setup the style, colors and other characteristics of your Control. Make sure the <em>Control_ID</em> is set to the same value that is used in the Dial messages (in this case it should be set to &quot;D01&quot;).</li>
<li><strong>Quit editing</strong>: Tap the <img src="https://dashio.io/wp-content/uploads/2021/07/pencil_quit_44.png" width="20"> <strong>Edit</strong> button again.</li>
</ul>

The Dial on the <strong>Dash</strong> app will now show the random Dial values as they arrive.

The next piece of the puzzle to consider is how your IoT device can receive data from the <strong>Dash</strong> app. Lets add a Knob and connect it to the Dial.

In the <strong>Dash</strong> app you will need to add a <strong>Knob</strong> control onto your <strong>Device View</strong>, next to your <strong>Dial</strong> control. Edit the <strong>Knob</strong> to make sure the <strong>Control ID</strong> of the Knob matches what you have used in your Knob messages (in this case it should be &quot;KB01&quot;), then quit edit mode.

Continuing with the example, in the Arduino code we need to respond to messages coming in from a Knob control that we just added to the <strong>Dash</strong> app. To make the changes to your IoT device we add a callback, <code>processIncomingMessage</code>, into the MQTT connection with the <code>setCallback</code> function.

```
// This example uses an Arduino MKR NB 1500 board

#include <DashioMKR1500.h>

#define DEVICE_TYPE "SAMD LTE"
#define DEVICE_NAME "ArdyWardy"

// MQTT
#define MQTT_USER      "yourMQTTuserName"
#define MQTT_PASSWORD  "yourMQTTpassword"

DashDevice dashDevice(DEVICE_TYPE);
DashMQTT mqtt_con(&dashDevice, true, true);
DashLTE lte(true);

int dialValue = 0;

void processIncomingMessage(MessageData *messageData) {
    switch (messageData->control) {
    case knob:
        if (messageData->idStr == "KB01") {
            dialValue = messageData->payloadStr.toFloat();
            String message = dashDevice.getDialMessage("D01", dialValue);
            mqtt_con.sendMessage(message);
        }
        break;
    }
}

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
    
    Serial.begin(115200);
    delay(2000);

    dashDevice.name = DEVICE_NAME;

    mqtt_con.setCallback(&processIncomingMessage);
    mqtt_con.setup(MQTT_USER, MQTT_PASSWORD);

    lte.attachConnection(&mqtt_con);
    lte.begin();
}

void loop() {
    digitalWrite(LED_BUILTIN, lte.cellConnected);

    lte.run();
}
```

We obtain the Knob value from the message data payload that we receive in the <code>processIncomingMessage</code> function. We then create a Dial message with the value from the Knob and send this back to the <strong>Dash</strong> app. Remember to remove the timer and the associated Dial <code>ble_con.sendMessage</code> from the <code>loop()</code> function.

<p>When you adjust the Knob on the <strong>Dash</strong> app, a message with the Knob value is sent your IoT device, which returns the Knob value into the Dial control, which you will see on the <strong>Dash</strong> app.</p>

<p>Finally, we should respond to the STATUS message from the <strong>Dash</strong> app. STATUS messages allows the IoT device to send initial conditions for each control to the <strong>Dash</strong> app as soon as a connection becomes active. Once again, we do this from the <code>processIncomingMessage</code> function and our complete code looks like this:</p>

```
// This example uses an Arduino MKR NB 1500 board

#include <DashioMKR1500.h>

#define DEVICE_TYPE "SAMD LTE"
#define DEVICE_NAME "ArdyWardy"

// MQTT
#define MQTT_USER      "yourMQTTuserName"
#define MQTT_PASSWORD  "yourMQTTpassword"

DashDevice dashDevice(DEVICE_TYPE);
DashMQTT mqtt_con(&dashDevice, true, true);
DashLTE lte(true);

int dialValue = 0;

void processStatus(ConnectionType connectionType) {
    String message((char *)0);
    message.reserve(1024);

    message = dashDevice.getKnobMessage("KB01", dialValue);
    message += dashDevice.getDialMessage("D01", dialValue);

    mqtt_con.sendMessage(message);
}

void processIncomingMessage(MessageData *messageData) {
    switch (messageData->control) {
    case status:
        processStatus(messageData->connectionType);
        break;
    case knob:
        if (messageData->idStr == "KB01") {
            dialValue = messageData->payloadStr.toFloat();
            String message = dashDevice.getDialMessage("D01", dialValue);
            mqtt_con.sendMessage(message);
        }
        break;
    }
}

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
    
    Serial.begin(115200);
    delay(2000);

    dashDevice.name = DEVICE_NAME;

    mqtt_con.setCallback(&processIncomingMessage);
    mqtt_con.setup(MQTT_USER, MQTT_PASSWORD);

    lte.attachConnection(&mqtt_con);
    lte.begin();
}

void loop() {
    digitalWrite(LED_BUILTIN, lte.cellConnected);

    lte.run();
}
```

<h3 id="toc_saf">Store and Forward</h3>

<p><strong>New in 1.2.2.</strong> A device that's only on the <strong>Dash</strong> server now and then (to save power, or over a costly connection) can still be controlled from the app while it's away: the server holds the app's commands, sends them when the device next connects, and keeps the device's last states for the app to show. Store and forward is on for a device when its layout's provisioning setup includes <strong>SAF</strong> (set when you export the layout from the <strong>Dash</strong> app) and "Message Store &amp; Forward" is turned on for the device in your Dash account. The library can do its side for you:</p>

<div><pre><code class="language-none">mqtt_con.enableStoreAndForward(); // In setup(), before <code>lte.begin()</code>
</code></pre></div>

<p>At each login the device asks the server to hold its commands. The server then sends the held commands (as ordinary messages to your incoming message callback), followed by <code>SAF END</code>. When they're done, the status callback gets <code>safEnded</code>:</p>

<div><pre><code class="language-none">void onStatus(StatusCode statusCode) {
    if (statusCode == safEnded) {
        // Every held command has been to processIncomingMessage(): send the states, so the server keeps them
        mqtt_con.sendMessage(dashDevice.getPackageMessages(allStates()));
        // A device that connects now and then can go off the server after this
    }
}

void setup() {
    ...
    dashDevice.setStatusCallback(&amp;onStatus);
    mqtt_con.enableStoreAndForward();
    ...
}
</code></pre></div>

<p>Here <code>allStates()</code> is your own function that returns every control's message, as your reply to <code>STATUS</code> does.</p>

<p>Things to know:</p>

- The server remembers the request, so it takes effect from the next login. When no <code>SAF END</code> comes within 5 seconds (that first login, store and forward switched off for the device, an older server), <code>safEnded</code> comes anyway, and the serial monitor says so.
- Reply to each held command as usual (for a knob, send its new value), so the app and the server learn the new state.
- The server deletes the commands as it sends them, so disconnect only after <code>safEnded</code>.
- So that the app can show the device while it's offline, the server asks for the layout (see <a href="#toc_layout_upload">below</a>) when it doesn't have a copy. <code>safEnded</code> waits until the layout has been sent, so disconnecting on it doesn't cut the upload off.
- <code>SAF END</code> still reaches your incoming message callback, as before.
- It adds about 2.4 KB of flash (the layout upload included), and only to sketches that call <code>enableStoreAndForward()</code>.

<h3 id="toc_layout_upload">Sending the Layout to the Dash Server</h3>

<p><strong>New in 1.2.2.</strong> When the server has no copy of a store and forward device's layout, it asks the device for it. <code>enableStoreAndForward()</code> answers by itself. A sketch that does its own store and forward can call this instead, in <code>setup()</code>, before <code>lte.begin()</code>:</p>

<div><pre><code class="language-none">mqtt_con.enableLayoutUpload();
</code></pre></div>

<p>The layout goes to the server in pieces of 1000 characters, each one checked and acknowledged by the server, so a layout of any size gets there.</p>

<p>Without one of these calls the server doesn't get the layout, so a store and forward device should make one.</p>

- The server asks only when it has no copy of this layout, and it keeps a copy for each layout (by the hash that <code>WHO</code> sends). So it asks once, and again only after the layout changes.
- A piece the server doesn't acknowledge within 4 seconds, or reports as damaged, is sent again, up to 3 times. If it still doesn't get through, the upload stops, and the server asks again the next time the device connects.
- The serial monitor shows <code>Layout sent to the Dash server</code> when it's done.
- It adds about 1.8 KB of flash, and only to sketches that call it.

<h3 id="toc_time">The Time</h3>

<p>Your sketch doesn't need a clock for time graphs: a point sent with <code>getTimeGraphPoint(controlID, lineID, value)</code> carries no time, and the <strong>Dash</strong> app or server stamps it when it arrives. You only need the time to send your own timestamps, for example readings logged earlier. The board has no clock of its own (<code>time()</code> isn't set), but the LTE network gives the time:</p>

```
unsigned long now = lte.getTime(); // UTC seconds since 1970, or 0 until the network has given it
```

<p>Each call asks the modem, so call it when you need the time rather than in every <code>loop()</code>.</p>

<h2 id="toc_9">Layout Configuration</h2>

<p><strong>Layout configuration</strong> allows the IoT device to hold a copy of the complete layout of the device as it should appear on the <strong>Dash</strong> app. It includes all infomration for the device, controls (size, colour, style etc.), device views and connections.</p>

<p>When the <strong>Dash</strong> app discovers a new IoT device, it will download the Layout Configuration from the IoT device to display the device controls they way they have been designed by the developer. This is particularly useful developing commercial products and distributing your IoT devices to other users.</p>

<p>To include the Layout Configuration in your IoT device, simply follow these steps:</p>

<ul>
<li><strong>Design your layout</strong> in the <strong>Dash</strong> app and include all controls and connections that you need in your layout.</li>
<li><strong>Export the layout</strong>: Tap on the <strong>Device</strong> button, then tap the <strong>Developer / Export Layout</strong> button.</li>
<li>Tap the <strong>Export</strong> button. The Layout Configuration will be emailed to you.</li>
<li><strong>Copy and paste</strong> the C64 configuration text from the email into your Arduino code, assigning it to a pointer to store the text in program memory. Your C64 configuration text will be different to that shown below.</li>
<li><strong>The Layout Config Revision</strong> integer (CONFIG_REV), the third attribute of the DashDevice object, is optional. The device tells the <strong>Dash</strong> app a short code made from the layout, so the app sees a changed layout by itself and you no longer need to raise CONFIG_REV when you change the layout. Sketches that pass it still work.</li>
</ul>

```
const char configC64Str[] PROGMEM =
"vVNNc9owEP0rGZ09HWOapMPNxoFQbAxGIe10elCwgC1CYmQ5QDL896z8kbhJLr10fGDZfXor7dv3TKIgIr1fvx0yniQBRs+kKCAj"
"PaK+//wKMzmcTeHb+q5j9vEf1pkRh+TmJDgCJkka+xEmlkoarcQoxOQ4cDsWw2WWSHFKZMoFZznijS64Q3bsSHod13XInmkuTXko"
"XNgzmmcLJgqEXmPZgCm70PLXIRsO641JmQFFeu6XrotfjZqqHDAtER0klCaxvcBGHWKQsW23YiLH1qcG90ZyZT+HbKV66CuhNDLE"
"TCukckgGTAyUEOqQj7HePMCmG+xQc26hB8jM5pX10iHHD60879q7xgvvAK/pnnHe8yhMq8nTmx+0isJRnYr9aR3cTO6qKEqGVeAv"
"wiqYR31a4/tRHYSLxX2pYqNS4M9HfSuS0QKnMUCt5vCElY6HU15ryPA1xU7mpOd5dm4oS5VpXiyL3Suk87falXCWOlA64/ptMOzU"
"FLZrmTX5+w0YXheaXMj09uL9AaqZzMsNWZ5wXrZrzcxA5g9KK/JxRezpMg7UsWEPBFtu39U+kNsppKgz6XW7LWhrVrgkgA+fsF25"
"+Upyci718qO2Z9bjweVlMB2ledGd319lT3v/sGp7JvBT/LfXfAl5ubHeu4GW7vlfJilXHMSrFDFk0hJcBLbDZ45xa8q9AmnaeldG"
"wFV54LrVKroZ0M/d+A+eKSQY1IaQtn36t2ltGjpMp7dVGFA6aaJh7aD+AH3zTDL+CEs+56bYI5VEIZ0DrMDJWL5x4hml1fXDErYA"
"fqi3fbVO+SOG5/ML";

DashDevice    dashDevice(DEVICE_TYPE, configC64Str, CONFIG_REV);
```

Here is our Knob and Dial example, with MQTT connection through LTE and Layout Configuration added:

```
// This example uses an Arduino MKR NB 1500 board

#include <DashioMKR1500.h>

#define DEVICE_TYPE "SAMD LTE"
#define DEVICE_NAME "ArdyWardy"

// MQTT
#define MQTT_USER      "yourMQTTuserName"
#define MQTT_PASSWORD  "yourMQTTpassword"

const char configC64Str[] PROGMEM =
"vVNNc9owEP0rGZ09HWOapMPNxoFQbAxGIe10elCwgC1CYmQ5QDL896z8kbhJLr10fGDZfXor7dv3TKIgIr1fvx0yniQBRs+kKCAj"
"PaK+//wKMzmcTeHb+q5j9vEf1pkRh+TmJDgCJkka+xEmlkoarcQoxOQ4cDsWw2WWSHFKZMoFZznijS64Q3bsSHod13XInmkuTXko"
"XNgzmmcLJgqEXmPZgCm70PLXIRsO641JmQFFeu6XrotfjZqqHDAtER0klCaxvcBGHWKQsW23YiLH1qcG90ZyZT+HbKV66CuhNDLE"
"TCukckgGTAyUEOqQj7HePMCmG+xQc26hB8jM5pX10iHHD60879q7xgvvAK/pnnHe8yhMq8nTmx+0isJRnYr9aR3cTO6qKEqGVeAv"
"wiqYR31a4/tRHYSLxX2pYqNS4M9HfSuS0QKnMUCt5vCElY6HU15ryPA1xU7mpOd5dm4oS5VpXiyL3Suk87falXCWOlA64/ptMOzU"
"FLZrmTX5+w0YXheaXMj09uL9AaqZzMsNWZ5wXrZrzcxA5g9KK/JxRezpMg7UsWEPBFtu39U+kNsppKgz6XW7LWhrVrgkgA+fsF25"
"+Upyci718qO2Z9bjweVlMB2ledGd319lT3v/sGp7JvBT/LfXfAl5ubHeu4GW7vlfJilXHMSrFDFk0hJcBLbDZ45xa8q9AmnaeldG"
"wFV54LrVKroZ0M/d+A+eKSQY1IaQtn36t2ltGjpMp7dVGFA6aaJh7aD+AH3zTDL+CEs+56bYI5VEIZ0DrMDJWL5x4hml1fXDErYA"
"fqi3fbVO+SOG5/ML";

DashDevice dashDevice(DEVICE_TYPE, configC64Str, 1);
DashMQTT mqtt_con(&dashDevice, true, true);
DashLTE lte(true);

int dialValue = 0;

void processStatus(ConnectionType connectionType) {
    String message((char *)0);
    message.reserve(1024);

    message = dashDevice.getKnobMessage("KB01", dialValue);
    message += dashDevice.getDialMessage("D01", dialValue);

    mqtt_con.sendMessage(message);
}

void processIncomingMessage(MessageData *messageData) {
    switch (messageData->control) {
    case status:
        processStatus(messageData->connectionType);
        break;
    case knob:
        if (messageData->idStr == "KB01") {
            dialValue = messageData->payloadStr.toFloat();
            String message = dashDevice.getDialMessage("D01", dialValue);
            mqtt_con.sendMessage(message);
        }
        break;
    }
}

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
    
    Serial.begin(115200);
    delay(2000);

    dashDevice.name = DEVICE_NAME;

    mqtt_con.setCallback(&processIncomingMessage);
    mqtt_con.setup(MQTT_USER, MQTT_PASSWORD);

    lte.attachConnection(&mqtt_con);
    lte.begin();
}

void loop() {
    digitalWrite(LED_BUILTIN, lte.cellConnected);

    lte.run();
}
```

<h1 id="toc_10">Jump In and Build Your Own IoT Device</h1>

When you are ready to create your own IoT device, the Dash Arduino C++ Library will provide you with more details about what you need to know:

<a href="https://dashio.io/arduino-library/">https://dashio.io/arduino-library/</a>
