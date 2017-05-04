# 1. Description

The Extension should be useful in the following situations:
* The source code provided is incomplete or requests the installation of thirdy party frameworks or libraries;
* There is a large number of applications in the delivery folder;
* The source code is extracted from repositories (TFS, SVN,...) that have been populated from external suppliers;
* There is the need to analyze with CAST AIP the source code provided in the delivery folder;
* There is the need to compile and/or deploy the applications in the delivery folder.

## 1.1 How to use it

The Extension is an executable program provided with two interfaces: Windows Forms and Command Line.

The Windows Forms Tool can be lauched from the executable file DeliveryAlertsReport.exe and looks like this:

![](https://github.com/CAST-Extend/com.castsoftware.uc.DeliveryAlertsReport/blob/master/Form.png?raw=true)

The "CAST AIP Delivery Folder" parameter must point to the root of the CAST AIP Delivery Folder:

![](https://github.com/CAST-Extend/com.castsoftware.uc.DeliveryAlertsReport/blob/master/Form2.png?raw=true)

With the "Report Path" parameter It is possible to select the output path for the Excel Report produced by the tool (*.xlsx)

The creation of the report will start after pushing the "Generate Report" button.
There will be displayed a log in the "Log" box for all the operations until the completion of the report.

There is also the possibility to use the Command Line interface (i.e. for automation):

Usage: DeliveryAlertsReport-CLI.exe <DeliveryFolder> <ExcelReportPath> <LogFilePath>

## 1.2 Version

The table below indicates the current version of the Extension and history of versions.

* Version: 1.0.0
* Date: 4/05/2017
* Key Notes: First official release.

