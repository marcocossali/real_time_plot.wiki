# 1 FIRST STEP 
## 1.1 Hardware required ## 
* Kitra710C board
* 12V power supply
* 1 micro-usb cable
* 1 PC
* Wi-Fi access point with internet connection
## 1.2 Software required ## 
* [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* [Serial Plot](https://hackaday.io/project/5334-serialplot-realtime-plotting-software)
* [WinSCP](https://winscp.net/eng/download.php)
## 1.3 Configure micro USB OTG port ## 
* Plug the board at the power supply
* Plug the micro USB cable at the micro USB OTG port

![](https://raw.githubusercontent.com/wiki/marcocossali/real_time_plot/images/1.3_img1.png)

* Open PuTTY and connect the board with IP address
* Insert login: "root"
* Insert password: "root"
* Configure the micro USB OTG port with the following command

`cd /sys/kernel/config/usb_gadget`

`mkdir g1`

`cd g1`

`echo "0x1d6b" > idVendor`

`echo "0x0104" > idProduct`

`mkdir strings/0x409`

`echo "0123456789" > strings/0x409/serialnumber`

`echo "Foo Inc." > strings/0x409/manufacturer`

`echo "Bar Gadget" > strings/0x409/product`

`mkdir functions/acm.GS0`

`mkdir configs/c.1`

`mkdir configs/c.1/strings/0x409`

`echo "CDC 2xACM+ECM" > configs/c.1/strings/0x409/configuration`

`ln -s functions/acm.GS0 configs/c.1`

`ls /sys/class/udc/`

`echo "c0040000.dwc2otg" > UDC` 

* Open Control panel > Device manager to see the name of serial port

## 1.4 Upload the .c, .h and CMakeLists.txt files to the board ## 
* Open WinSCP and connect the board 

* In root folder, create a new directory (ex: real_time_plot_project)

* Upload the file .c, .h and CMakeLists

## 1.5 Build the project ##
* Open the terminal and open the directory before created

* Build the project

`cmake .`

![](https://raw.githubusercontent.com/wiki/marcocossali/real_time_plot/images/1.5_cmake.JPG)

`make`

![](https://raw.githubusercontent.com/wiki/marcocossali/real_time_plot/images/1.5_make.JPG)

* Run the project

`./real_time_plot /dev/ttySACX`

You should see this menù:

![](https://raw.githubusercontent.com/wiki/marcocossali/real_time_plot/images/1.5_menu.JPG)

## 1.6 Plot the datas from sensor on a graph with "Serial Plot" ##

* Open "Serial Plot" and select the serial port COMX with baudrate set to 115200

![](https://raw.githubusercontent.com/wiki/marcocossali/real_time_plot/images/1.6_SerialPlot.JPG)

* After run, select the choice from the menù and see the result to "Serial Plot"

![](https://raw.githubusercontent.com/wiki/marcocossali/real_time_plot/images/1.6_plot.JPG)


