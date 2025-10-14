exiftool <filename> 
exiftool <filename> | grep date
exiftool <filename> | grep location


Photo EXIF Data
EXIF stands for Exchangeable Image File Format; it is a standard for saving metadata to image files. Whenever you take a photo with your smartphone or with your digital camera, plenty of information gets embedded in the image. The following are examples of metadata that can be found in the original digital images:

Camera model / Smartphone model
Date and time of image capture
Photo settings such as focal length, aperture, shutter speed, and ISO settings
Because smartphones are equipped with a GPS sensor, finding GPS coordinates embedded in the image is highly probable. The GPS coordinates, i.e., latitude and longitude, would generally show the place where the photo was taken.

There are many online and offline tools to read the EXIF data from images. One command-line tool is exiftool. ExifTool is used to read and write metadata in various file types, such as JPEG images. The AttackBox already has exiftool installed; however, if you are using Kali Linux and don’t have exiftool installed, you can install it using sudo apt install libimage-exiftool-perl. In the following terminal window, we executed exiftool IMAGE.jpg to read all the EXIF data embedded in this image.
If you take the above coordinates and search one of the online maps, you will learn more about this location. 

SCALPEL
# 🔎 Scalpel Tool (File Carving)

## 📦 Install
```bash
sudo apt update && sudo apt install scalpel -y
sudo nano /etc/scalpel/scalpel.conf
scalpel -o <output_foldername> -c /etc/scalpel/scalpel.conf <filename>
