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
- attach the device to the gas meter (I suggest not to use a drill but e.g. hot glue ;) )
- get very good pictures (a 5 year old cellphone is much better than any webcam I bought)
- make each digit the same size (a lot of "convert" code may be required but only needs to be set up once)
- make the digits black on white background

Here is a result:
![fhem gas meter](https://www.call-home.ch/fhem_gas_meter.png)