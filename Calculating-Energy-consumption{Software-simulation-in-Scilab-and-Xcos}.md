The **battery** of an electric vehicle (EV) is one of the most important components since it dictates the dynamic performance, range and charging time of the vehicle. In order to calculate the size of the battery, we need two main inputs: the average energy consumption and the range of the vehicle.

## 1. Energy Consumption of a vehicle

There are two ways in which we can calculate the energy consumption of a vehicle
- NEDC Testing
- WLTP Testing

While the NEDC test determines test values based on a theoretical driving profile, the WLTP cycle was developed using real-driving data, gathered from around the world. WLTP, therefore, better represents everyday driving profiles.

### WLTC drive cycle
The average energy consumption of the vehicle *E-avg [Wh/km]* will be calculated on a homologation cycle. 

For our example, we are going to use the WLTC drive cycle. The test procedure WLTP (Worldwide harmonized Light vehicles Test Procedure) contains several driving cycles:

- Class 1 – low power vehicles with PWr <= 22
- Class 2 – vehicles with 22 < PWr <= 34
- Class 3 – high-power vehicles with PWr > 34

Where *PWr [kW/Tonne]* is the power-to-weight ratio, defined as the ratio between the rated engine power and kerb weight.


![CodeCogsEqn.png](https://demo.pflms.com/markdown_attachments/1772/gzY8nxYPS7KIXjkQlVadbw)


Our target is to convert the Hyundai i10 vehicle into a battery electric vehicle (BEV). Therefore we need to understand what is the current energy consumption of the vehicle. 

From the previous task, we can extract the maximum power and kerb weight from the spec table and calculate the power-to-weight ratio:


![CodeCogsEqn (1).png](https://demo.pflms.com/markdown_attachments/1773/EcSTuYyjAb0XcVWKF8jVgw)

>Since the vehicle’s PWr is bigger than 34, we are going to use the WLTC Class 3 driving cycle to calculate the energy consumption.


![Speed-profile-for-WLTC-Class-3-driving-cycle.png](https://demo.pflms.com/markdown_attachments/1774/PJmsmJWVxpFEor6rbgbxIQ)*Image: Speed profile for WLTC Class 3 driving cycle*


The parameters of the WLTC Class 3 cycle are summarised in the table below:

|                                   | Low   | Medium | High  | Extra High | Total |
|-----------------------------------|-------|--------|-------|------------|-------|
| Duration, s                       | 589   | 433    | 455   | 323        | 1800  |
| Stop duration, s                  | 150   | 49     | 31    | 8          | 235   |
| Distance, m                       | 3095  | 4756   | 7162  | 8254       | 23266 |
| % of stops                        | 26.5% | 11.1%  | 6.8%  | 2.2%       | 13.4% |
| Maximum speed, km/h               | 56.5  | 76.6   | 97.4  | 131.3      |       |
| Average speed without stops, km/h | 25.3  | 44.5   | 60.7  | 94.0       | 53.5  |
| Average speed with stops, km/h    | 18.9  | 39.4   | 56.5  | 91.7       | 46.5  |
| Minimum acceleration, m/s2        | -1.5  | -1.5   | -1.5  | -1.44      |       |
| Maximum acceleration, m/s2        | 1.611 | 1.611  | 1.666 | 1.055      |       |

The method to calculate the energy consumption is straight forward and it makes use of the Scilab/Xcos simulation environment. 

----
## 1. Setting up the Simulation Environment

We will now need to install and Setup Scilab, Follow the steps below to install and set it up.

### Step 1. Download Scilab

Click [here](https://www.scilab.org/download/6.1.0) to go to Scilab website, under the Download section and choose your installation package. For windows operating systems the are two versions: 32 and 64-bit. Download the one matching your operating system.

When the download is complete you’ll have on your disk drive a *.exe file (e.g. Scilab-5.4.0.exe)

### Step 2: Run *.exe file


![1_install_Scilab_Windows.png](https://demo.pflms.com/markdown_attachments/1775/-EWvireGlLJqyPasGB7mdQ)

Execute the downloaded *.exe file. Make sure that you have administrator rights on your operating system.

Click on the “Run” button.

### Step 3: Select the language to be used during the installation process

Use the drop-down list to select **English**

After the language selection, click on the “OK” button.

### Step 4: Launch the Scilab Setup Wizard


![3_install_Scilab_Windows.png](https://demo.pflms.com/markdown_attachments/1776/3_D1RiN9RwIXmGpaTB_7yg)

Click the “Next” button.

### Step 5: Read the License Agreement

select “I accept the agreement” and click on the “Next” button.

![4_install_Scilab_Windows.png](https://demo.pflms.com/markdown_attachments/1777/s5uFDlXa99djKoKsKZQCyQ)


>If you press the “Back” button you’ll go to the previous installation step. Clicking on the “Cancel” button will abort the installation process.

### Step 6: Review all installation settings

Click next till installation starts

### Step 7: Launch Scilab
At the end of the installation, if you check the box for “Launch Scilab” when you click the “Finish” button, Scilab will be launched.

Click the “Finish” button to exit the Setup Wizard.


![12_install_Scilab_Windows.png](https://demo.pflms.com/markdown_attachments/1779/ojlliQzTLDIpcc99lELM-Q)


When you launch Scilab you’ll get the start screen as in the image above

---
## 2. Building an Environment

Create a folder Named **"Electric vehicles"** on the desktop, or wherever you like.

This will be the folder where all our project files are stored.

**Important note! unless all the required files are stored in the same folder, the simulation won't work.**

----- 

## 3. Acquiring the WLTC Test cycle Data

Click on the link below to download the data, Make sure you store it in the Electric vehicles folder created in the previous step.

[Download WLTP-DHC-12-07e.xls](https://demo.pflms.com/markdown_attachments/1780/BBDYix0qAUzkv4FVzSxZ-w)

## 4. Importing Xls (Excel) data into Scilab and Xcos.

There is a predefined Scilab function that can read the content of *.xls files. The Scilab function **xls_read()** reads a sheet from an Excel file and saves the data in the Scilab workspace. 

The **xls_read()** function reads an Excel sheet given a logical unit on an Excel stream and the position of the beginning of the sheet within this stream. It returns the numerical data and the strings contained by the Excel cells.

The **read_xls()** function can be used to read all sheets from an Excel file in one function with a single function call.

The function can be called as:
```
[Value,TextInd] = xls_read(fd,Sheetpos) 
```
**where:**

- **fd** – a number: the logical unit on the Excel stream returned by xls_open() Scilab function
- **Sheetpos** – a number: the position of the beginning of the sheet in the Excel stream. This position is one of those returned by xls_open()
- **Value** – a matrix of numbers: the numerical data found in the sheet. The cells without numerical data are represented by NaN values
- **TextInd** – a matrix of indices with the same size as Value. The 0 indices indicate that no string exists in the corresponding Excel cell. A positive index I point to the string SST(i) where SST is given by xls_open()

**Don't worry, You don't have to type your own code! it will be given to you in the coming steps! this is just to make you understand what the code does**

**Important note:** Only Excel file version (2003) are handled.

### Let’s import the data describing the WLTP speed profile. The file can be found here:

The data will be first imported into Scilab, stored into a variable, and used later in Xcos for simulation purposes.

**Step 1**. Save the *.xls file after downloading, in the current Scilab working folder, i.e "Electric vehicles"

---
**Step 2**. Open the *.xls file and examine the data you want to import. 


![xls.jpg](https://demo.pflms.com/markdown_attachments/1781/qbn5dUHX0CuM6eMuLneloA)

In this example, the data is located in the second sheet, named **WLTC_class_3**. We will import the WLTP speed profile, which consists of time values and speed values. 

- **The time values**, in s, beginning in the 8th row and 3rd column (C), with value 0. 

- **The speed values**, in kph, begin in the 8th row and 5th column (E), with value 0.0. If you scroll down towards the end of the table, you’ll see that the last data points are in the row 1808.

---
**Step 3**. Open SciNotes (Applications>Scinotes) and create a script file with the following content:

```
clear()
clc()
//Decode ole file, extract and open Excel stream
[fd,SST,Sheetnames,Sheetpos] = xls_open('WLTP-DHC-12-07e.xls');
//Read second data sheet
[Value,TextInd] = xls_read(fd,Sheetpos(2));
//close the spreadsheet stream
mclose(fd);
//load WLTP time and speed values in structure
WLTP.time = Value(8:1808,3);
WLTP.values = Value(8:1808,5);
//plot WLTP speed profile
plot(WLTP.time,WLTP.values)
xgrid()
xlabel("Time [s]")
ylabel("Vehicle speed [kph]")
title("Pupilfirst")
```

The file is opened with the Scilab function xls_open(). The data from the second sheet, Sheetpos(2), is read by the xls_read() function and assigned to the Value variable. Further, the WLTP time and speed values are assigned to the WLTP structure.

Notice that from the variable Value we extracted the data between rows 8 and 1808 and columns 3 and 5, as described in Step 2.

Save the Scilab script as *.sce file in the same Scilab folder ("Eectric vehicles" folder).

---
**Step 4**. Run the Scilab script and visualise the data.

After running the script we’ll get the following graphical image:


![Graphic window number 0.png](https://demo.pflms.com/markdown_attachments/1782/svClmkYXq6wTGwhLCBAfVw)

As you can see, the data has been correctly imported, all 1800 time and speed values being plotted.

---
### **Now that we have our Simulation environment up and running! lets move on to simulating our energy consumption in our vehicle

### Simulating WLTC Drive cycle to get accurate range figures.

Now that we have set up our environment, its time to move forward and start our simulation.

But first, we need to understand all the mathematical expressions that go into calculating the energy consumption of a vehicle! as we will be simulating with the help of these equations.


The method to calculate the energy consumption is pretty  straight forward The steps are as follows:

1. Determine the mathematical expression of the energy consumption
2. Create a Scilab script file (*.sce) for the vehicle parameters (input data)
3. Create the Xcos block diagram (*.zcos)
4. Run the simulation on the WLTC driving cycle
5. Create a post-processing script (*.sce) and analyse the result

#### Mathematical expression of the energy consumption
The energy consumption is calculated based on the road loads. The total road load F-tot [N] is the sum of the inertial force, road slope force, road load (friction) force and aerodynamic drag force.

---
![CodeCogsEqn (2).png](https://demo.pflms.com/markdown_attachments/1783/qPGRIt6H_s_A0xvzYWjgaw)

where:

- Fi [N] – inertial force
- Fs [N] – road slope force
- Fr [N] – road load force
- Fa [N] – aerodynamic drag force

---
The **inertial force** is given by the equation:

![CodeCogsEqn (3).png](https://demo.pflms.com/markdown_attachments/1784/QLUoAPPqYJ5R701MPww-Pw)


where:

- mv [kg] – total vehicle mass
- av [m/s2] – vehicle acceleration

---
The **vehicle acceleration** can be calculated as:


![CodeCogsEqn (5).png](https://demo.pflms.com/markdown_attachments/1787/ENQAXtjtiYtnuIlTwxB1vg)

where:

- Δv [m/s] – speed difference
- Δt [s] – time difference

---
The **road slope** force is given by the equation:


![CodeCogsEqn (6).png](https://demo.pflms.com/markdown_attachments/1786/0AoSPcyRavLTMVNV9g0lgw)

where:

- g [m/s2] – gravitational acceleration
- αs [rad] – road slope angle

---
The **road load (friction) force** is given by the equation:


![CodeCogsEqn (7).png](https://demo.pflms.com/markdown_attachments/1788/oQU4RlVfj4SHoza2liss5Q)

where:

- crr [-] – road rolling resistance coefficient

---
The **aerodynamic drag** force is given by the equation:


![CodeCogsEqn (8).png](https://demo.pflms.com/markdown_attachments/1789/oX1GC7jW4iSRIp9p_b26Iw)

where:

- ρ [kg/m3] – air density at 20 °C
- cd [-] – air drag coefficient
- A [m2] – vehicle frontal area
- vv [m/s] – vehicle speed

---

The **total power** P-tot [W] is calculated as the product between the total road forces and the vehicle speed:


![CodeCogsEqn (9).png](https://demo.pflms.com/markdown_attachments/1790/7EqGOoMNc_NgLZjXOIzCZA)

---

By integrating the total power over time (for the whole duration of the cycle), we get the total energy consumption E-tot [J]:


![CodeCogsEqn (10).png](https://demo.pflms.com/markdown_attachments/1791/a9T--OB6_DkjT7YVKaW5xQ)

All the equations above will be used in the Xcos block diagram in order to calculate the energy consumption of the vehicle over the drive cycle.

## Lets begin by Entering the Vehicle parameters (input data).

Below is the script that will be implemented In **scinotes** Similar to the previous chapter, where we inserted the script to import the excel file

```
vehMassKerb = 110 ; // [kg]
vehMassDriver = 80; // [kg]
vehMassfm = 1.05; 
vehMass = vehMassKerb * vehMassfm + vehMassDriver; // [kg] 
vehg = 9.81; // [m/s^2]
vehcd = 0.52; 
vehfa = 0.46; // [m^2]
vehro = 1.202; // [kg/m^3]
roadSlope = 0; // [rad]
roadCrr = 0.02; 
```


![vehicle parameters.jpg](https://www.pupilfirst.school/markdown_attachments/3233/2sdo_eZVA1ZPngAjMprXLQ)

**Once pasted, Click on save and execute. via the execute tab above,**

Here, 
- **vehMassKerb** = kerb weight of the vehicle
- **vehMassDriver**  = weight of the driver
- **vehMassfm** = Mass factor
- **vehMass** = total mass of the vehicle
- **vehg** = acceleration due to gravity.
- **vehcd** = Coeff of drag
- **vehfa** = vehicle frontal area
- **vehro** = air density at 20 °C
- **roadSlope** = Angle of inclination of the road in radians
- **roadCrr** = road rolling resistance coefficient

---
## Now To simulate it in XCOS

Xcos provides a modular approach for complex system modeling, using a block diagram editor. Xcos models are compiled and simulated in a single run. 

**Make sure you have Scilab open**

**With Scilab opened, you can launch Xcos in several ways:**

- by clicking the toolbar icon Xcos toolbar icon


![utilities-system-monitor-65x65.png](https://demo.pflms.com/markdown_attachments/1793/pYC6PM6jHzY9psHfcTpEKw)


- or, from the menu bar, by clicking **Applications -> Xcos**
- by entering at the Scilab console: **xcos**

When Xcos is launched, two windows are opened by default:

1. A palette browser
2. An editing window


![Xcos-Palette-Browser-Libraries-and-Blocks-227x300.jpg](https://demo.pflms.com/markdown_attachments/1794/xceEUJXKY7Ysi0Zp3wagRQ)*1. Pallete browser*

The Palette browser has two panes. The left pane contains the list of available predefined palettes (libraries). The right pane contains the available blocks for each palette. By clicking another palette in the left pane, a new set of blocks will appear on the right pane.


![Xcos-new-model-file.jpg](https://demo.pflms.com/markdown_attachments/1795/tur-g5QpFbppPgAJRsJWdg)*2. Xcos editing window*

The editing window is the Xcos workspace for developing new models (diagrams). In order to add blocks in the diagram, select the block from the palette browser and drag & drop in the editing window. 

You can also add block to the diagram by right-clicking the block in the library and Add to -> “name of the diagram“.

----

Now that you know the how to open the editor! i request you to play around and Build the block diagram given below by dragging and dropping all the blocks from the palette.

>Here is a PDF tutorial Explaining how to get yourself familiar with Xcos - [Download Pdf](https://demo.pflms.com/markdown_attachments/1799/hZD5Ts_9vW009i5TZQ7zxg)
>
>Another tutorial here might help
[Xcos for beginners](https://demo.pflms.com/markdown_attachments/1818/RjZWh2rVfeO8_-S-f6KzLg)
  
After you have Built the Block diagram! you will need to change some settings. 

1. click on **Simulation** in the top bar and select **setup**,
2. And enter "1800" in the **Final integration time** as the Test cycle only runs for 1800 seconds. so we will be integrating from 0 to 1800.


![setup.jpg](https://demo.pflms.com/markdown_attachments/1800/sA0wddyBX3vnVaJaB9TieQ)

* The Xcos block diagram model is run for 1800 s, which is to total duration of the WLTC drive cycle. 

* A Clock block is used to generate a time step of 1 s. This time step is set because the input data (WLTC speed profile) is sampled at 1 s. 

* The Xcos block diagram model is run for 1800 s, which is to total duration of the WLTC drive cycle. A Clock block is used to generate a time step of 1 s. This time step is set because the input data (WLTC speed profile) is sampled at 1 s. The speed profile is read with a From workspace block. 

* We have already uploaded the speed profile in the previous chapter. basically uploading the excel sheet into a structure variable called **WLTC** containing the speed values and time (e.g. WLTC.time and WLTC.values


Since the sample time is 1 s, which means Δt = 1, the vehicle acceleration will be calculated as the difference between the current speed value and the previous speed value. In the WLTC driving cycle, the road slope is considered 0 rad, therefore will not have any influence on the energy consumption.

Depending on the sign of the total power, we can distinguish between the acceleration and braking (deceleration) phases of the vehicle. The integration of the power, for a Δt = 1, gives the energy. The acceleration and braking energies are calculated separately and then summed up to give the total energy.

#### From the Block diagram above

By dividing the last calculated value of the Average energy needed for propulsion of the vehicle **(737.95 Wh)** to the total length of the **WLTC drive cycle (23.266 km)**, we get the average energy consumption of the vehicle, **31.7 Wh/km.**

### Data post-processing
Using a Scilab script we can plot the drive cycle simulation result. In this particular case we are going to plot only the acceleration, braking and total energy.
```
plot(WLTC_vehTotEgy_kWh.time, WLTC_vehTotEgy_kWh.values,'k')
plot(WLTC_vehAccEgy_kWh.time, WLTC_vehAccEgy_kWh.values,'r')
plot(WLTC_vehBrkEgy_kWh.time, WLTC_vehBrkEgy_kWh.values,'b')
xgrid()
xlabel('Time [s]','FontSize',2)
ylabel('Energy [kJ]','FontSize',2)
title('Pupilfirst','FontSize',2)
legend('Total','Acceleration','Braking',2)
```

Running the above script will generate the following plot.


![WLTC-energy-consumption.jpg](https://demo.pflms.com/markdown_attachments/1801/0v8LdyHqyXhKud6DdOfQIg)

The same model can be used for any other vehicle, the only change needed being the input parameters update. Also, the simulation can be run for different drive cycles, like FTP or NEDC or for custom cycles which can include also a road gradient.

### Once we complete the simulation! we can get the average energy consumption! based on this we will be selecting a battery for our vehicle.


>The Average energy needed for propulsion of the vehicle over WLTC drive cycle is **31.7 Wh/km.** *This value will be used to calculate the total energy required to design the high voltage battery.*



![block diagram.jpg](https://www.pupilfirst.school/markdown_attachments/3234/FIm5zt4tZaYBn4bMAeOqUQ)

Now that we have calculated our average energy needed for propulsion of the vehicle with respect to a WLTC Drive cycle, we can take that data and move on to selecting a battery to accommodate the energy consumption,

The battery parameters have a significant influence on other components and attributes of the vehicle, like:

- Maximum traction motor torque
- Maximum regeneration brake torque
- Vehicle range
- Vehicle total weight
- Vehicle price

**Pretty much all major aspects of a pure electric vehicle (EV) depend on the parameters of the battery.**

Before we move on to selecting our battery, we need to calculate All the secondary appliances in a vehicle that will require power as well,

Because on top of the energy needed for propulsion **i.e Ep= 31.7 Wh/km calculated in the previous chapter,** the battery must supply the energy for the vehicle’s auxiliary devices Eaux [Wh/km], like 12 V electrical systemetc. Also, we have to consider the efficiency of the powertrain ηp [-] during the conversion from electrical energy to mechanical energy.

![CodeCogsEqn (19).png](https://demo.pflms.com/markdown_attachments/1809/ZFN6zbtzgahEYD9rYWPOxw)*(1)*

The prolonged electrical loads (headlights, multimedia, etc.) and intermittent loads (brake lights, horns, etc.) use on average **40 W** of electrical power. 

The duration of the WLTC cycle is 1800 s (0.5 h), which gives energy of 20 Wh for the auxiliary loads. 

If we divide it to the length of the WLTC driving cycle (23.266 km), we get an average energy consumption for the auxiliary loads E-aux of 0.86 Wh/km.

Even if Wh/km is not really energy but factorized energy, since it’s divided per unit of distance (km), for simplicity, we are going to refer to it as average energy.

The direct current (DC) supplied by the battery is converted into alternated current (AC) by the inverter. This conversion is taking place with an associated loss. Also, the electric motor and driveline have some losses which we need to consider. For this exercise, we are going to use an average efficiency ηp of 0.9 from the battery to the wheel.

**Replacing the values with **Ep = 31.7 and Eaux = 0.8** in (1) gives the average energy consumption**




![average energy consumed.png](https://www.pupilfirst.school/markdown_attachments/3235/CbnWYI_kw4amc5axkKK_1A)

The battery pack will be designed for average energy consumption of **35.75 Wh/km.**
