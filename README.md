## Run FlowGrapher from the command line

Open a terminal in the repository folder that contains `FlowGrapher.py` and `Data/`. With Python 3 installed, set up and activate a virtual environment on macOS or Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install pandas numpy scipy matplotlib
```

Run the script with `python3 FlowGrapher.py`. Close the first plot window to see the second. The script saves the first plot as `plot.png` in the current folder, replacing any existing file with that name.

Data/archiveData - Old Data from calibration, tests, and miscellaneous tries
Data/nonflowArchive - Old data from the nonflow box
Data/mainData/box1 - Old data from the first iteration of the flow box
    Data/mainData/box1/ambient-50s - Data runs with a elapsed time of approximately 50s
    Data/mainData/box1/ambient-180s - Data runs with a elapsed time of approximately 180s
Data/mainData/box2 - Old data from the first iteration of the flow box
    Data/mainData/box2/ambient-120s - Data run 1 with a elapsed time of approximately 120s
    Data/mainData/box2/ambient-120s-2 - Data run 2 with a elapsed time of approximately 120s
    Data/mainData/box2/ambient-120s-3 - Data run 3 with a elapsed time of approximately 120s

Data/mainData/box2/humidityData - Contains all data fron the final iteration of the box, including up to date flow conditioning devices and reliable measurements.
    humidityData/evapData, humidityData/new, humidityData/old all contain a number of various data runs using this setup, most of which were thrown out due to unreliable session-to-session results, leaks that occured during the run, clogging of instruments, or sensor failures

humidityData/extraNew contains the cleanest data, with runs taken over the course of ~8 hours, during relatively constant ambient temperature (Air conditioning swinging lab temperatures <2K/hour), with flow running through a stack of dessicants and ~50 ft of submerged plastic tubing as a heat exchanger. 

Specifically for the extraNew folder, 4 separate flow rates were used, which can be observed using the goruping of the dots on the second plot created by FlowGrapher.py During each of the run within each flow rate, the dessicants absorbed moisture, losing their ability to remove increase moisture, such that the first runs of the day were the driest, and subsequent runs naturally had higher initial moisture content. The file name of extraNew contains the ending relative humidity of the inlet sensor, as opposed to the flow rate. You may observe the broad inlet humidity ranges as 19-20%, 32-40%, 51-53%, and 62-64%. 

Between each run, which lasted about 2 minutes each, there was about 2-5 minutes for the system to recover to a static initial condition. I was unsure of what the required recovery time might have been, so this interval was set by the required to ensure no leaks or major failures of the tubing, make fixes if applicable, save the data to hard drive, and consistency. A similar 2 minute run was done before any of the data files in extraNew to ensure the first run received the same recovery time.

Contact Alan Gao for further information
