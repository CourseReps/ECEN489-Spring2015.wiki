##Introduction 
The goal of this project was to associate a collected MAC address with an image of its user. This was done using 4 directed Wi-Fi antennas, Facial recognition software, a ping sensor, a microcontroller to adjust antenna gain, and a server to tie everything together. Essentially, when the ping sensor detects someone is in the antenna overlap area, a message is sent to the server, which then checks if any single MAC address is detected on all 4 antennas. If there is a single MAC address detected on all 4 antennas, a signal is sent to the Facial Recognition software to take a picture. If there is not a unique MAC address detected on all 4 antennas, the gains of the antennas are adjusted to try and create said scenario. Once the signal to take a picture is sent, the Facial Recognition software captures an image, processes it, and determines if a single face is present in the image. If a single face is present, the image is sent to the server, where the MAC address and users image can now be associated. 

##RF Can-tenna  
##Server  
##Facial Recognition  
##Microcontroller  
##Conclusion