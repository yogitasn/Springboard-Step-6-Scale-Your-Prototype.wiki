Python script for downloading the files from Seattle Open Data to Azure file share. 

Paid Parking Data is available for the city of Seattle from **2012 to Present**. With the exception of year 2020 (pandemic) all other years had files of about 42 GB. Downloading the files was not straightforward as each file has a unique code associated with you. To fully automate the ingestion process, the the code was fetched automatically using Selenium and Headless Chrome browser. To make the script work, we need chromedriver that matches the user's chrome version. Script was triggered via Azure VM and saved directly to file share. The download process for a single 42 GB file took about 3 hours i.e. 8 * 3 =24 hours to download files for year 2012-2019 and 1.5 hours to download file for the year 2020

Script also downloads the Seattle Blockface data as well.

