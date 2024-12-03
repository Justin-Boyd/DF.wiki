# Task 1

Create an Evidence folder on the desktop, then open "FTK Imager" from the Tools directory and select the Logical Drive option to create a logical disk image of the D: drive.

![Task 1](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Forensic%20Imaging%20Using%20FTK%20Imager/Task%201.png)

# Task 2

Add a destination image using the E01 format; when prompted to provide details, specify the following:
* Set the case number as [date]-001.
* Set the evidence number as 001.
* Other evidence information is optional for this practice.
* Select the Evidence directory on the desktop as the image destination folder.
* Name the file 001-d-drive and set "0" as the fragment size.

Any of the remaining settings can be left with the default values or blank. Review the settings and click "Start" to initiate the cloning.

![Task 2](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Forensic%20Imaging%20Using%20FTK%20Imager/Task%202.png)

# Task 3

Validate that the data in the disk image was not corrupted by checking the hash values in the popup window after the imaging process is complete in FTK Imager.

![Task 3](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Forensic%20Imaging%20Using%20FTK%20Imager/Task%203.png)

# Task 4

Repeat the disk imaging process in FTK Imager, this time using the RAW (dd) image format option for the same D: drive. When prompted for information about the case, specify the evidence number as 002, use "002-d-drive" as the image destination name, and use the information from the previous task to fill in the rest.

![Task 4](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Forensic%20Imaging%20Using%20FTK%20Imager/Task%204.png)

# Task 5

Once again, validate that the data in the disk image was not corrupted by checking the hash values in the popup window after the imaging process is complete in FTK Imager.

![Task 5](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Forensic%20Imaging%20Using%20FTK%20Imager/Task%205.png)

# Task 6

Using the "Properties" option in Window's File Explorer, compare the two generated images (E01 and RAW) in terms of file size, creation time, and any other noticeable differences. You can also view the generated reports for each disk image file.

![Task 6](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Forensic%20Imaging%20Using%20FTK%20Imager/Task%206.png)