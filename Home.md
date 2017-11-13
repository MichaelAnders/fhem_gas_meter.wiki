Welcome to the fhem_gas_meter wiki!

Determine gas meter usage via a cellphone/webcam and code and push it to fhem

Requirements:
- a webcam or a cell phone (I use an old cellphone as the camera is a million times better than a webcam)
- "imagemagick" and "cuneiform" which can be installed on Linux

Idea:
- do_gas is executed via a cron job (every minute)...
- triggering a picture ("take_pic") from the device used...
- convert the picture so that every digit interested in is stored in a separate file ("get_gas")...
- use OCR to get the current gas meter counter into text ("convert_gas" and verify that the counter is valid ("diff_ok" e.g. not less than before, not higher than a maximum possible e.g. 6m3 per hour)...
- if result is valid send the data to fhem

The recognition rate is very pretty good in my opinion. And it's very fast as well!

Good practice I found so far was:
- place the device close to the gas meter
- attach the device to the gas meter (I suggest not to use a drill, better is maybe hot glue ;) )
- get very good pictures (a 5 year old cellphone is much better than any webcam I bought)
- make each digit the same size (a lot of "convert" code may be required but only needs to be set up once)
- make the digits black on white background

Here is a result:
![fhem gas meter](https://www.call-home.ch/fhem_gas_meter.png)

Here is the picture used for converting to text (after "get_gas" was executed with successful OCR):
![photo](https://www.call-home.ch/photo_for_analysis.jpg)

Steps required:
- install the required software mentioned above
- download / clone the project
- make all files executable (chmod +x *)
- adjust how your photo shall be taken ("take_pic")
- adjust the data so that you get the correct digits into a jpg file ("get_gas")
- then execute "do_gas" to see the result

Once that works:
- in "convert_gas", define dummy attributes in fhem for the values you want to transmit (e.g. gasdiffkw, gasdiffcosts) in and also define where to send the data to (e.g. 192.168.100.102)
- set up a cron job to run as often as you like (not every attempt will work, so I chose to run this every minute)