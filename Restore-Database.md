# Restore Database

* Download Database from [Here](https://github.com/excelbd/IHM-TUSO-PRODUCTION-SETUP/raw/main/TUSO.bak)
* Login to your portainer
* Click Primary

![image](https://user-images.githubusercontent.com/92359442/200754629-d30cb74b-ae0a-4af8-be7d-354c1c4a7d25.png)

* Go to `Volumes`
* Search with `ihm-tuso_tuso_data` > `browse` > `data` > `Click Upload Icon`

![image](https://user-images.githubusercontent.com/92359442/200761458-0051091a-0868-45a7-a7a6-00662fc6c2e9.png)

* Select the Database `path` and restore 

* Connect your `Database` with `SSMS` 

 - **Hostname:** `Your Server IP`,`1433`
 - **User:** `sa`
 - **Password:** `Excel-ASP@2022`

* Restore the `TUSO.bak` file which you have already Downloaded in your Local Machine. 