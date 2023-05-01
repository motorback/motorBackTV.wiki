------------
I. Introduction
------------
This program can be used for automating back tests using trade strategies on tradingview.com  Users must have an account
on tradingview.com, be familiar with saving/editing chart layouts, and how to choose/utilize back testing strategies.

Download Latest Program Release Here: https://github.com/motorback/motorBackTV/releases

------------
II. PC Requirements
------------
- OS: Windows 7 or newer (developed/tested on Windows 10 & Windows Server 2012)                                            
  Linux and MAC support pending
- Java: Java 8 or newer  (developed/tested on Java 8)
- Browser: FireFox (ver. 110) or Chrome (ver. 112)

NOTE: Program Developed and Tested With Browser Installed At Default Locations...
- C:\Program Files\Mozilla Firefox\firefox.exe
- C:\Program Files (x86)\Google\Chrome\Application\chrome.exe
	
------------
III. Quick Start Directions
------------
Sample configuration options and files are provided to quickly get the program running once extracted on the users PC.
1. Download Chrome driver or FireFox driver.
2. Double click the motorBackTV_vX.XX.jar file to open the program console window.
3. Input the Trading View URL of desired chart and back test strategy for properties #1 and #2.
4. Complete the browser choice properties #5 thru #9.
5. Click "START BACK TEST" button at bottom of console window to start back testing.

-------------
IV. MotorBackTV Console Screen
-------------
Double clicking the motorBackTV_vX.XX.jar file to open the MotorBackTV console screen. This window will serve as the main
control center for configuring, starting, stopping back tests.  It contains two tabs, "Configuration" and "Live Options".

**Configuration Tab**                                                                                                    
Includes configuration properties of back tests and serves as a back test launch pad.                                      
                                                                                                                           
![Configuration In Action Gif (if Gif not loading, try refreshing or try on a non mobile browser)](https://user-images.githubusercontent.com/45340523/139591409-ef685e60-97b6-4d9a-98f6-10781cb9d8d8.gif)

**Live Options Tab**                                                                                                    
The options become enabled when a back test is started showing three cancel/abort options (Stop After Current Pair, Stop After Current Candle, and ABORT NOW) and three status indicators (Current Pair, Current Candle, and Status).  Once a cancel option is clicked, depending on the custom "confirmationPrompt" setting, a prompt will show to confirm the action.  The bottom area captures the log info as it is generated during back testing. This info is also saved in the output of the motorBackRunLog file.
                                                                                                                           
![Live Options In Action Gif (if Gif not loading, try refreshing or try on a non mobile browser)](https://github.com/motorback/motorBackTV/blob/master/misc/liveOptionsGif.gif?raw=true)

**Results Tab**                                                                                                    
After the back test is completed or stopped, the results of the back test will be displayed and sorted by Net Profit for each pair.  This info is saved as a CSV in the output of the motorBackSortedResults file.
                                                                                                                   
<!--![Results Tab PNG|width=50px](https://github.com/motorback/motorBackTV/blob/master/misc/motorBackResultsTab.PNG)-->
<img src="https://github.com/motorback/motorBackTV/raw/master/misc/motorBackResultsTab.PNG" height="1080" width="950" alt="Results Tab">

------------
V. File List
------------
- **motorBackConfig.properties**		- Contains the saved back test configuration
- **motorBackReporter_v0.1_beta.xlsm**	        - MS Excel document capable of generating detailed report of back test results
- **motorBackTV_v0.2.0_beta.jar**		- Program executable file, double click to open configuration console and back test launcher
- **binanceUSDT.txt**				- Sample list of USDT pairs		
- **binanceBTC.txt**				- Sample list of BTC pairs
- **binanceETH.txt**				- Sample list of ETH pairs
- **fxUSD.txt**				        - Sample list of FOREX pairs
- **nysenasdaqUSD.txt**				- Sample list of NYSE and NASDAQ pairs
- **candleList1.txt**				- Sample list of candle/ordersize
- **(6) .csv files**				- Sample CSV files that can be imported into the Excel Workbook
- **README.txt**				- Brief program description of requirements and operations
- **folderStructureExample.JPG**		- Folder structure example

- **chromedriver.exe**		- NOT SUPPLIED - Required file for program use of the Chrome browser. 
				      	         Download  here: http://chromedriver.chromium.org/downloads
- **geckodriver.exe**		- NOT SUPPLIED - Required file for program use of the FireFox browser. 
						 Download here: https://github.com/mozilla/geckodriver/releases
-------------
VI. Folder List
-------------
- **motorBackOutputs**		- REQUIRED - Location of program output files which include four types of log files for - each test run.
- **pairLists**			- REQUIRED - Location of pair list files
- **candleLists**		- REQUIRED - Location of candle list files
- **chromedriver_win32**	- NOT SUPPLIED - Location of chromedriver.exe which is used in conjunction with the Chrome browser
- **geckodriver-v0.23.0-win64**   	- NOT SUPPLIED - Location of geckdriver.exe which is used in conjunction with the FireFox browser

-------------
VII. Program Setup
-------------
**After Downloading "MotorBackTV_vX.XX.zip"**
1. Unzip file to location of your choice.
2. Install or verify the installation of either FireFox and/or Chrome web browser, preferrably in the default locations. 

**Acquire The Appropriate Web Driver**
1. The web driver is used by the program to initialize and interface with the browser of choice.
2. For Chrome, download the web driver from here: http://chromedriver.chromium.org/downloads
3. For FireFox, download the web driver from here: https://github.com/mozilla/geckodriver/releases
4. Store this file anywhere on the hard drive, the location will need to be referenced in the MotorBackTV console "Configuration" tab. For convenience, its recommended to save in the MotorBackTV program folder.

**Review Configuration Settings**
1. Double click the motorBackTV_vX.XX.jar file to open the MotorBackTV console window. A "Configuration" and a "Live Options" tab will be shown in the window. The "Configuration" tab contains the settings used for each back test. Hover your cursor over the labels for more detailed information about a particular property. The "Live Options" tab contains three cancel/abort options, three lines of back test status indicators, and a back test run log console at the bottom that receives log information as the back test is in process.                                                                                                    
2. Input URL of Trading View chart where specified.  Be sure that the desired back test settings of this chart are saved on trading view.  The only trading view back test settings that will be modified by this program is the "Order Size" within the "Properties" tab of the settings window.
3. Set name of back test strategy to use. The name must be identical to how it is displayed in Trading View's strategy 
pull down selection to be properly selected.
4. In the "pairLists" folder, create or modify a list of currency/stock pairs to be back tested. Use the provided sample lists as a guide for proper formatting to ensure the pair list is parsed accurately. Click "Browse" button to locate this file.
5. In the "candleLists" folder, create or modify a list of candle lengths (time frames) with a corresponding order size. Use the provided sample lists as a guide for formatting.  This list of candle and order sizes will be back tested for each pair in the designated pair list. Click "Browse" button to find and store the location of this file.
6. Set browser of choice.
7. Complete browser settings for browser of choice.  Click "Browse" button to find and set the location of required files.  Hover your cursor over the labels for more detailed information for these settings. See below two examples of acquiring the desired chrome profile.                                                                                                
![chrome profile example](https://github.com/motorback/motorBackTV/blob/master/misc/chromeProfileExample.JPG?raw=true)
8. Set program behavior for closing browser window upon test completion or error, default is "true".
9. Set default exchange to use if missing from pair list file.
10. Enter access key where specified if sent one from motorbacktv@gmail.com for beta testing, otherwise, leave blank for a demo to perform a max of 15 tests at a time. Send email to motorbacktv@gmail.com if interested in beta testing.
11. Review description of pair cycle, candle cycle, and properties window click delays. Set custom delays or leave as is. These may need to be increased later depending on browser speed. The delays are randomized within a range of +25% and -25% for the configured delay length.  Hover your cursor over the setting labels for more detailed information.

-------------
VIII. Program Operation
-------------
1. When settings are complete, click "START BACK TEST" and the "Live Options" tab will be activated and settings will be saved. Before the back tests begin, the configuration settings will be validated first.  If there is an issue, the field of the invalid setting will be highlighted in red. Hovering the cursor over the field will reveal directions on how to correct the setting.
2. After successful validation, the browser of choice should open a new window and eventually navigate to the given TradingView chart once the settings are parsed successfully.
3. When the chart is loaded, the "Live Options" tab will begin providing status updates.
4. While the back tests are processing, any manual interaction with the new browser window may cause errors and the back test to stop.
5. After testing is complete, you will be able to modify settings and start another series of back tests from the "Configuration" tab. The browser window will also close depending on the setting for "closeBrowserUponTestCompletion".
6. It is advised to close the browser window that was used for testing before starting another series of tests to prevent any issues. 
7. The MS Excel Report Generator will be ready to import and process the new CSV files in the "motorBackOutputs" folder.
8. Review the "motorBackRunLog.txt" file in the "motorBackOutputs" folder for a detailed summary of the back test process.

-------------
IX. Program Inputs
-------------
The program takes three files for input, a properties file, a pair list file and a candle/orderSize list file.  The text files are read by the program from top to the first blank/empty line.  Any text below this blank line will not effect the operation of the program and can be used to store alternate lists and notes. The program home directory is where the location of the motorBackTV_vX.XX.jar file is saved.

**Properties File** - This file contains the configuration options for each back test and is loaded into the console upon opening of program.

**Pair List** - This file will be used to acquire the list of pairs that will be tested.  Currently, the format of each pair value can be
read in the file as carriage-return separated values or comma separated values or a combination of both. Each pair can be a combination
of the exchange and currency with a colon for separation (ex. "BINANCE:XRPUSDT") or just the currency (ex. XRPUSDT).  If only the
currency is found, the exchange property in the configuration file will be used as the exchange.  The format of these pairs must be in
the same format accepted in Trading View's pair search box or the pair will not be found and flagged as invalid. 
See provided sample files.

![Pairs](https://github.com/motorback/motorBackTV/blob/master/misc/pairsListExample.JPG?raw=true)
<!--
![Stocks](https://drive.google.com/uc?id=1Sfz4388M7Mapq5_uV3JBCvrjI_sVfU3e)

![BTCUSD Pairs](https://drive.google.com/uc?id=18BbvIXxrjFxZC1EQTbbI2FTMfo7W93TC)

![FOREX Pairs](https://drive.google.com/uc?id=1RpGvbr7SlVtAEDRJSro_1J-cR_4QbNEK)
-->

**Candle/OrderSize List** - This file will be used to acquire the list of candles and order sizes that will be tested. Currently, the format 
of each candle/orderSize value will be read in the file as comma separated values or carriage-return separated values or a combination of
both. Each value must be a combination of a candle and order size, separated by a colon (ex. "candle=5:ordersize=100" = 5 minute candle 
with 100 order size). The candle size value format must match what is acceptable by Trading View or it will not be recognized by Trading View, see below examples and the provided sample files.
- Digits for minutes, or first letter of the word for longer candles.
- Examples: 1, 5, 30, 60, 1440, H, 2H, 6H, D, 5D, 3W, 6M

![Candle Order Size List](https://github.com/motorback/motorBackTV/blob/master/misc/candleListExample.JPG?raw=true)

**Strategy and Chart Properties Syntax** - On each candle, the program has the ability to also adjust strategy settings in the "Input" tab of "Format" settings window, and also can adjust chart symbol properties in the "Symbol" tab of "Chart Properties". See below example of the required syntax for these adjustments included in the Candle list file. The name/title of each setting needs to be spelled exactly how it appears on the site for the program to recognize it. Check box values should be set as "true" or "false".  Drop down selections should be spelled exactly as they appear in the drop down options for the program to select it.  Any settings that are not found or recognized will be reported in the log file

![Strategy and Chart Properties Example](https://github.com/motorback/motorBackTV/blob/master/misc/strategiesChartProperties.PNG?raw=true)

-------------
X. Program Outputs
-------------
The program will output four files after each execution: motorBackRunLog, motorBackRunDataLog, motorBackData CSV file, and
motorBackTradeListData CSV file. Samples of these files are provided to help potential users setup the configuration options and test 
the report generator.

**motorBackRunLog.txt** - Will include a step by step summary of the program actions and information attempting to describe encountered issues.
Any pair/candle combination that results in "NO DATA" in the "Strategy Tester" or as an invalid entry will be detected and skipped.
These types of occurrences will be noted in this file for later review by the user.

**motorBackRunDataLog.txt** - This is a read friendly data file that includes the data points stored in the "Overview" tab of 
the "Strategy Tester" window.

**motorBackData.csv** - This is a CSV output of the data points stored in the "Overview" tab of the "Strategy Tester" window.  This 
file can be imported into the supplied Excel Report Generator.  See sample CSV files in "motorBackOutputs" folder.
<!--
**motorBackTradeListData.csv** - This is a CSV output of the data stored in the "List of Trades" tab of the "Strategy Tester" window.  This 
file can be imported into the supplied Excel Report Generator.  See sample CSV files in "motorBackOutputs" folder.                    
-->
-------------
XI. MS Excel Report Generator
-------------
Supplied is a single MS Excel document capable of generating a detailed report of the data collected from the "Overview" and 
"List of Trades" tabs in the "Strategy Tester" tab of Trading View.  The Excel document reads the "motorBackOutputs" folder for
CSV files to import. This folder name must remain the same, if changed, a new one will be created. On the first tab of the Excel file,
two button options are given.  For "Create Trade Summary Report", a "RawData" worksheet will be created that stores the data from the imported CSV file, a Full Sorted Results worksheet, and a separate worksheet for each pair that is tested.  The "Reset Report" option just deletes any generated worksheets taking the work book back to a new report state.  The work book will be reset anyway before the generation of a new report.
                                              
<!--![reportMain](https://github.com/motorback/motorBackTV/blob/master/misc/reportMainPage.JPG?raw=true)-->
![reportMain](https://github.com/motorback/motorBackTV/blob/master/misc/motorBackExcel5.PNG?raw=true)

**Create Trade Summary Report** - Creates a report that includes one Full Results worksheet, the worksheets that follow summarize the Trading View "Overview" tab that uses data points (Net Profit, Total Closed Trades, Percent Profitable, Profit Factor, Max Drawdown, Avg Trade, Avg No. of Bars In Trades) plotted against Order Size creating simple graphs for each data point. For example, a test with 30 pairs and 30 candles will generate a workbook with 30 worksheets that 
includes 210 graphs (7 graphs per worksheet).

![report sorted results](https://github.com/motorback/motorBackTV/blob/master/misc/motorBackExcel6.PNG?raw=true)

![summary charts](https://github.com/motorback/motorBackTV/blob/master/misc/reportSummaryChart.JPG?raw=true)

<!--                                                                                                                            
![tradeSummary](https://github.com/motorback/motorBackTV/blob/master/misc/reportTradeListChart.JPG?raw=true)

**Create Trade List Report** - Creates a report which summarizes the "List of Trades" tab data that includes the data and generated 
"Equity vs Drawdown" graphs, similar to ones that are shown in the "Overview" tab for each pair. For example, a test with 30 pairs and
10 candles will generate a workbook with 30 worksheets and 300 graphs (10 graphs per worksheet). Due to Excel memory limitations, a
limit for number of graphs that can be generated per worksheet is set at 100. For pairs with more than 100 tested candles, the generated
graphs will be split over multiple worksheets.  For example, a pair with 250 tested candles will require 3 worksheets. While the report
is being generated, a progress bar will be shown with information displaying the progress status, pair by pair and candle by candle.

![MotorBackTV Report Generator1](https://github.com/motorback/motorBackTV/blob/master/misc/reportProgressIndicator.JPG?raw=true)

![MotorBackTV Report Generator2](https://github.com/motorback/motorBackTV/blob/master/misc/reportTradeListChart.JPG?raw=true)
-->

NOTE: TradingView Chart History Limits:                                                                                 
        Free account - 5,000 candles/bars are available for testing                                                    
        Paid account - 10,000 candles/bars are available for testing

