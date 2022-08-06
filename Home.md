# Python environment
python 3.7+
# Requirements
* PyQt5 for GUI
* pyqtgraph for terminal widget
* opencv-python for live camera stream
* qdarkstyle for GUI widget decoration
* psdrive for driving Hamilton device 
> psdrive package, developped by Timo Fuch, is not open to public yet! If you need one copy, you will have to make a request to prof. Olaf Magnussen (magnussen@email.uni-kiel.de) first to get permission to use it.
# Motivation
PSD_controller is developped to achieve continuing electrolyte exchange during electrochemical measurments through driving two pairs of Hamilton syringe pumps in an automatic way. In the advance exchange mode, two pairs of syringes will alternate to allow continuing electrolyte exchange. During measurment, one set (setA) of syringe pair is connected to the EC cell for exchange, while the other one (setB) will get itself ready for next exchange cycle with one syringe being filled and the other one being drained. When the exchangable electrolyte in setA is used up, the valves will switch over accordingly to start another exchange cycle with setB. While setB is in the process of the electrolyte exchange, setA will refill/drain the associated syringe and wait for the completion of exchange at setB. This exchange alternation (setA <--> setB) will go on and on until electrolyte solution in the reservior bottle is used up.
# Connect the device to cell with tubings
Two possible ways you can make the connection.
![pump connection cartoon](https://github.com/jackey-qiu/PSD_controller/blob/master/doc/imgs/mvp_configs.png)

# Step-by-step operation guide
1. Download PSD_controller to your local computer, and also request the psdrive package from Prof. Magnussen and install it (run `python setup.py install`)

2. In a terminal, cd to PSD_controller folder, and find the main script file psd_app.py. Run the command in the terminal: `python psd_app.py` (`python psd_app.py -o demo`will launch the app in a demonstration mode, which doesn't require to connect to the pump. This is for education purpose.). After that you should see the main GUI widget pop up like this.
![main_gui](https://github.com/jackey-qiu/PSD_controller/blob/master/doc/imgs/main_gui_at_starting.PNG)

3. Then you should load the pump server configuration file by clicking the icon (second from left) in the tool bar. 
![init](https://github.com/jackey-qiu/PSD_controller/blob/master/doc/imgs/init.PNG)

A new dialog widget will pop up (see above), open the config file (by default search *yml files in PSD_controller/config_files). If you have tango-control system running (like at a beamline), then you can register the pump server in the system using Astor/Jive and get the server running. Then in the yml file, give the tangoname, which you have named the device server in the tango system. In the other case, if you run the server in a stand-alone way, then leave the tangoname as it is. In both cases, you need to change the serialport connecting to the pump, which can be found in device manager. Once done, click update. In the first case, you can just click load and should be all set. In the second case (stand-alone mode), you would need to start the server in a terminal. To do that, just click the button 'Generate Server CMD'. copy that command to a new terminal and hit enter. Here you start the pump server in the background. This is done only once at the beginning. After the server is successfully launched, click 'load' button to find all devices. From the server terminal, you should see all devices are found. Any error message showing there mean something is wrong. After all devices are found, you can click the InitAll button underneath to initialize all devices (4 T vales + 4 syringe pumps + one MVP vale pump). Close the dialog and go back the the main GUI frame.

4. For better description, let us name the syringes as S1, S2, S3 and S4 from left to right on the main GUI frame. By default, S1 and S2 syringes are connect to its reservoir bottle with 250 mL electrolyte solution. If this is not the case, you can change it accordingly in the SettingsTable tab widget as shown below. 

![setting table](https://github.com/jackey-qiu/PSD_controller/blob/master/doc/imgs/setting_table.PNG)
You just need to change the last two columns of first two rows (the name of electroyltes and the amount). To take effect of the change made, click ApplySettings button. You can save the settings for future use by clicking the SaveSettings button.

5. Fill one syringe to move on (click the third icon in the tool bar), give the index of the syringe (choose either 1 or 2). Hit OK to fill the specify syringe.

6. Fill dead volume of tubings by cliking the fourth icon in the tool bar. In the dialog, specify the syringe index for the operation of this step, the amount of solution to the waste (done at first), the amount of solution to cell (done afterwards) and repeated times and the associated speed according to your needs.

7. Initialize the exchange by clicking the fifth icon in the tool bar. In the advance exchange mode, the S1 and S2 will be filled while the other two will be drained. In the simple exchange mode, one syringe (S1 or S2) will be filled while another one syringe will be drained (S3 or S4). Read below to learn the difference between simple exchange mode and advance exchange mode. 

8. Change the exchange volume, exchange rate, refilling rate, prepressure volume, prepressure rate, leftover volume accordingly. 

9. Now you are ready to exchange electrolyte. Simply click the exchange button (droplet with a curved arrow) either in the tool bar or in the GUI widget frame at middle. During exchange, the underlying logic goes like this:
![logic map](https://github.com/jackey-qiu/PSD_controller/blob/debug/doc/PSD%20cheatsheet%201.png)

10. During exchange, you can adjust the size of droplet. This feature is designed specially for hanging miniscus cell. To puff the miniscus, press the large droplet icon. To shrink the miniscus, press the small droplet icon. In the process of adjustment, the rates of the pushing syringe and pull syringe will be adjusted in a way that the pushing syringe will move faster (for puffing miniscus) or slower (for shrinking miniscus) than the pulling syringe.  The main idea is that the exchange is still going on during the miniscus size adjustment.

11. If you want to stop the exchange, just click the STOP button or Ctr+C shortcut key. You can resume the exchange after you stop it by clicking the exchange button again.

12. If there is some camera device connecting to your computer, you can direct the live stream of camera frames to the main GUI frame. Just click the 'start cam' button. The camera index is counted from 0. For example, if there are two cameras, the indexes are 0 and 1, respectively. Pick the right index for the camera view. In here, you can also catch the camera frame to be stored in the local computer.

**NOTE**: Each syringe can be operated seperately from the WorkStation tabWidget. Change the valve channel, speed and amount. Click Pick. button to pull the syringe and Disp. button to push the syringe. 

**advance/simple exchange**: In the advance exchange mode, two pairs of syring pumps will work alternately to achive a real all-the-time exchange. In the simple exchange mode, only one pair of syringe pumps will work for exchange. Therefore, the single pair of pumps need to stop to be refilled/drained from time to time to result in an intermittent exchange mode. In both modes, for continual exchange the Auto checkBox need to be checked. If not, the exchange will stop at the end of first cycle. You can refill/drain the associated syringes manually to move on to next cycle of exchange.

**terminologies**: Prepressure volume is the volume of electrolyte to dispense to waste before exchange. The purpose for that is to remove possible air column existing in the top part of syringe. Leftover vol is the amount of electrolyte to be remained in the syringe before switching status. For example, if the leftover vol is 1000 uL, the pushing syringe for exchange will stop when the rest of the electrolyte volume in the syringe is 1000 uL. The purpose of this is also to avoid pushing bubbles sticking to the plunger to cell. 

**Advance topic**: this is an advanced topic for registering pump server in a running tango-control system 
1. Copy the PumpServer.exe to the specified DeviceServers/bin folder in tango-control system (tango keep checking this folder for new exe or bat files to be treated as Tango device server files). The PumpServer.exe file can be found in PYTHON FOLDER\Scripts after you install the package using pip.
2. open Jive from Astor
3. In Jive, go to Edit then click 'Create Server', just fill in the blank fields
   Server: PumpServer/test (note test can be replaced with any string you want)
   Class: PumpServer
   Devices: test/PumpServer/1 (test need to be matched with that in Server field, 1 is just indexed number, you can register more than one device reconized by this index number)
4. Once registered, the PumpServer/test should be shown up in the server list in the Astor panel, where you can start/kill/restart the server. If the server is running, it will run all the time as long as the tango-control system is up. You can connet the the server from PSD_controler client by giving the tangoname in the yml file (read text above).

**Remote connect to a running server device**
1. You always need a main client running on the computer directly connecting to the pump through usb port. This main client is responsible for configuring the device.

![init](https://github.com/jackey-qiu/PSD_controller/blob/master/doc/imgs/init.PNG)

2. See the figure above. Then you can connect to the device server remotely by providing IP address and exposed port of the computer where the tango-control system is running (usually the beamline computer), the exposed port should match the configured MySQL tango database port. Then give the Device name, which you specify from Jive. Hit Create client button, you should be now connected to the pump server and can operate the pump now.
