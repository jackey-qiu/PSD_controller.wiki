# Enviroment
python 3.7+
# Requirements
* PyQt5 for GUI
* pyqtgraph for terminal widget
* opencv-python for live camera stream
* qdarkstyle for GUI widget decoration
* psdrive for driving Hamilton device 
> psdrive package, developped by Timo Fuch, is not open to public yet! If you need one copy, you will have to make a request to prof. Olaf Magnussen (magnussen@email.uni-kiel.de) first to get permission.
# Motivation
PSD_controller is developped to achieve continual electrolyte exchange during electrochemical measurments through driving two pairs of Hamilton syringe pumps in an automatic way. In the advance exchange mode, two pairs of syringes will alternate to allow continual electrolyte exchange. During measurment, one set (setA) of syringe pair is connected to the EC cell for exchange, while the other one (setB) will get itself ready for next cycle of exchange with one syringe being completly filled and the other one being empty. When the exchangable electrolyte in setA is used up, the valves will switch accordingly to start exchange with setB. While setB is in charge of the exchange, setA will refill/empty the associated syringe and wait for the completion of setB. This (setA <--> setB) will go on and on until electrolyte solution in the reservior bottle is used up.
# Step-by-step operation guide
1. Download PSD_controller to local computer, and also request psdrive package and install it (run `python setup.py install`)
1. In a terminal, cd to PSD_controller folder, and find the main script file psd_app.py. Run the command in the terminal: `python psd_app.py`. After that you should see the main GUI widget pop up like this.
1. Then you should load the pump server configuration file by clicking the icon (second from left) in the tool bar. A new dialog widget will pop up, open the config file (by default search *yml files in PSD_controller/config_files). Here you need to change only one thing, the serialport, which can be found in device manager. Once done, click update. Now click the button 'Generate Server CMD'. copy that command to a new terminal and hit enter. Here you start the pump server in the background. This is done only once at the beginning. After the server is successfully launched, click 'load' button to find all devices. From the server terminal, you should see all devices are found. Any error message showing there mean something is wrong. After all devices are found, you can click the InitAll button underneath to initialize all devices (4 T vales + 4 syringe pumps + one MVP vale pump). Close the dialog and go back the the main GUI frame.
1. For better description, let us name the syringes as S1, S2, S3 and S4 from left to right on the main GUI frame. By default, S1 and S2 syringes are connect to its reservoir bottle with 250 mL electrolyte solution. If this is not the case, you can change it accordingly in the SettingsTable tab widget as shown below. You just need to change the last two columns of first two rows (the name of electroyltes and the amount). To take effect of the change made, click ApplySettings button. You can save the settings for future use by clicking the SaveSettings button.
1. Fill one syringe to move on (click the third icon in the tool bar), give the index of the syringe (choose either 1 or 2).


# Logic flow chart
![logic map](https://github.com/jackey-qiu/PSD_controller/blob/debug/doc/PSD%20cheatsheet%201.png)
