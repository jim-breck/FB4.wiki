## Getting Started
### Steps to download, install and run Fish Bioenergetics 4.0

The application uses __R__ as a computing language and __RStudio__ as the supporting interface. You will need both of these programs in order to be able to run Fish Bioenergetics 4.0 on your computer.

1. Go to http://cran.r-project.org and download the latest version of __R__ that is compatible with your computer (Windows or Mac).
2. Go to http://www.rstudio.com/products/rstudio/download/ and download the latest version of RStudio under "Installers for supported platforms" that is compatible with your computer (Windows or Mac).
3. Once both programs have been installed, save the Fish Bioenergetics 4.0 (FB4) folder from this website onto your desktop.
4. In RStudio, select __File -> Open File...__ and double click on the "server.R" file found in the FB4 folder on your desktop.
5. In RStudio, go to __Session -> Set Working Directory -> Choose Directory...__ and select the FB4 folder you just saved on your desktop. Once the folder has been selected, press the select (in Windows) or open (in Mac) tab.
6. You will now need to download the "shiny" package, which will allow you to run the application. To do so, go to __Tools -> Install Packages...__ and type __shiny__ under __Packages (separate multiple with space or comma)__. Then, click on __Install__. This might take 1-2 minutes.
7. You are now all set to run the application. To do so, select the __Run App__ tab found in the upper right corner of the script window. 
Note: In some versions of RStudio, the __Run App__ tab does not appear. In that case, type runApp() in the __Console__ window (lower left window) and insert the FB4 folder path inside the parentheses. The folder path should be inside brackets and should look something like: 
runApp("/Users/daviddeslauriers/Desktop/PhD/FB4") 
Once done, press __Enter__ and the application should run.
8. __Warning:__ Any alteration to the R script will result in the application to either be modified or not function. If you inadvertently modify the code, just make sure you do not save the server.R or ui.R files before closing and re-opening them again.
