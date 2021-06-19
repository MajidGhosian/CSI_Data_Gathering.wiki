# Channel State Information (CSI)
Channel State Information (CSI) is a property of a communication link that attracts a lot of attention in recent years. CSI data shows how the signal propagates from transmitter to receiver and based on the propagation patterns, researchers achieve lots of information about the propagation environment. For example, the human body is one of the objects in the environment that can reflect the received signal (propagation). So, based on the difference of propagated data, we can decide which activities or gestures the user had done. You can learn more about this property from [its page in wikipedia](https://en.wikipedia.org/wiki/Channel_state_information).

# Data Gathering
As you probably know, for gathering this data we need at least two devices: one transmitter and one receiver. The transmitter is the device that sends the Wi-Fi signal and the receiver is the device that receives the sent signal (We can use transceivers instead of each of them. transceivers are devices that can transmit and receive at the same time). These devices could be commercial devices like laptops, personal computers, mobile phones, routers, and so on, or any chipsets with a Wi-Fi antenna.
## Tools
There are many tools developed for gathering CSI data using different hardware. You must know that **each tool only works on some specific hardware not all of them**. You can see some popular ones as follow:
* Intel 5300: For using this tool you need to have the Intel 5300 NIC at least on one of your devices (transmitter or receiver). You can read more about this tool [here](https://dl.acm.org/doi/abs/10.1145/1925861.1925870). I didn't find a step-by-step installation guide for this tool.
* Atheros: For using this tool, you should have an Atheros NIC on your device. They believe that it works on all Atheros NICs but only some of them are tested. You can find the details of this tool [here](https://wands.sg/research/wifi/AtherosCSI/). There is a step-by-step installation guide for this tool.
* Wi-ESP: This tool was presented in 2020. For using this tool you don't need to have a specific network card on your laptop or PC but you only need to buy at least one ESP 32 chipset which is around $15. Although there is a [paper](https://www.researchgate.net/publication/341446512_Wi-ESP-A_tool_for_CSI-based_Device-Free_Wi-Fi_Sensing_DFWS), and a [Github](https://wrlab.github.io/Wi-ESP/) for this tool, I couldn't find a specific step-by-step installation guide for it. There is some code in their Github about udp_server, udp_client, and so on but there is no detailed guideline to show how it should be installed.
* ESP32 CSI Toolkit: For using this toolkit like the previous one, you need at least one ESP32 chipset. This toolkit contains a detailed installation guide and is easy to use. You can find the details about this toolkit [here](https://stevenmhernandez.github.io/ESP32-CSI-Tool/).

You can see the summary of the explanation as follow:
* **Intel 5300**
a device with specific hardware,
a step-by-step guideline **X**
* **Atheros**
a device with specific hardware,
a step-by-step guideline **✓**
* **Wi-ESP**
ESP32 microcontroller,
a step-by-step guideline **X**                  
* **ESP32 CSI Toolkit**
ESP32 microcontroller,
a step-by-step guideline **✓**

I installed 3 of them (except Intel 5300) and couldn't reach the result except in the last one. For using the ESP32 CSI toolkit you only need to follow the steps of [this link](https://github.com/StevenMHernandez/ESP32-CSI-Tool). I only used their active_ap project to create an access point using ESP32.
After I set the configuration in `make menuconfig` I build it on the ESP32 by `make flash monitor`. It creates an access point (AP) by my preset SSID and password. Then connected to the access point using another device (my mobile phone) and the results appear on the AP console as you can see in the following image:
![CSI Data](https://github.com/MajidGhosian/CSI_Data_Gathering/blob/main/CSI%20Data.png)
The AP will receive the CSI data dynamically until my device is connected to it. After you received this data you can save it into the file and do your analysis (Machine Learning or etc) on it.


