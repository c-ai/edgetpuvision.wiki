[Original Stackoverflow Question](https://stackoverflow.com/questions/55385943/google-edgetpu-cant-get-pwm-to-work-with-python)

> What is channel and pin and how it is been used ?

**Answer:** `Channel` is like `lane` as if `PIN` is a high-way, some chip/pin support multiple `channel` some doesn't, you can figure this one out by using the following command(Using EdgeTPU for example, other Linux SOC should be similar): 
`cd /sys/class/pwm`  then do a `ls` should show multiple chip/pin like `
pwmchip0  pwmchip1  pwmchip2`, let say you want to know how many `channel/lane` is `pwmchip0` support, then you `cd pwmchip0` and then `cat npwm` it should give you a number, for EdgeTPU it showing `1` which means 1 channel/lane supported for `pin PWM1`. You can do the same for `pwmchip1  pwmchip2 ... pwmchip#` 
(FYI, all the pin from EdgeTPU are support 1 channel only) 


> Why I'm not able to get PWM(1,1) PWM(2,2) to work ?

This is the fun part, I have too much to say about this. 

**Short Anwser:** `THEIR DOCUMENT IS WRONG.` `it should be PWM(Pin,Channel)` 

**Long Anser**: In [here][1] it says you should initial the **PWM** as `PWM(Channel, Pin)` but by look at its implementation, it should be `PWM(Pin, Channel)` according to the [code][2]. and another great example of PWM standalone module [here][3](Highly suggest any EdgeTPU user go with this one instead of the `python-periphery`). 
I have [PR][4] to update their document, but I want to say, their PWM definitely have not been tested by any means. Otherwise,the misleading info should have noticed by now. (TBH, the project seems dead, no update over a year, not even sure if my PR will get merged or not. Future Work: if my document correction PR get approved, I will work on get the stand alone PWM module PR to the python-periphery library)



> So,did everything working as it suppose to be after get PWM to work in
> the code ?

**Answer:** Unfortunately **not**, I'm currently running into another issue in which the output voltage are not stable at all. So, here is what I did to test:

I set up both `Raspberry Pi 3+ Model B` and the `EdgeTPU Coral Board` with `50hz` PWM with `5%` duty cycle. Since both device have GPIO output 3.3V, My theory is, their output should be identical, but they are NOT. 

Here are the voltage measured by using a Arduino UNO board: [Pi][5] vs. [EdgeTPU][6]. (Note: all the voltage should be divide by 10). You can see there is a clear pattern(PWM) in the Pi output, alternating around 1.8v.  but if you look at the EdgeTPU output, you can see the voltage is all over the places and it is much lower voltage (1.1v vs 1.8v). 

it clearly to me something wrong with the EdgeTPU PWM output, So I did further research. found out from the (limited) [document][7], it says 

> All GPIO pins have a **90k pull-down resistor** inside the iMX8M SOC that
 is used by default during bootup, except for the I2C pins, which
 instead have a pull-up to 3.3V on the SOM. However, **these can all be
 changed with a device tree overlay that loads after bootup**.

Which lead me suspect the `90k pull-down resistor` might have lower the output voltage due to the fact of this formula `V=IR`. So, I'm thinking change the `device tree overlay` at bootup as it instructed. but, guess what, there is no documents on how to change it besides the following line from the `overlays.txt` file:

```
# List of device tree overlays to load. Format: overlay=<dtbo name, no extenstion> <dtbo2> ...
overlay=
```
I have searched all over the place, there is no document regarding to how does Mendel Linux device tree overlay should be configured. so, I'm currently stuck, If you know the answer, please share it, I would much appreciated. 

I will share this question to the Coral Support team as well to see if they will get me any response.(FYI, I did send something to them back when I posted the original question, haven't hear anything from them yet, even tho their website says `We try to respond to inquiries within one business day — but often you'll get a response even quicker, usually a few hours.`) so, wish me luck. Will keep this answer updated if hear anything back. 


Here is the passage/question I would like to convey to **Google/Google Cloud/Google EdgeTPU/Google Coral Board** teams also:

 - Why choose python-periphery as the default library to implement GPIO 
   and PWM ?   
 - Why choose the Mendel Linux as the default OS, when there is no site/document or any sort to be found ?


  [1]: https://github.com/vsergeev/python-periphery#pwm
  [2]: https://github.com/vsergeev/python-periphery/blob/master/periphery/pwm.py
  [3]: https://github.com/scottellis/pwmpy
  [4]: https://github.com/vsergeev/python-periphery/pull/26
  [5]: https://github.com/CharlesCCC/edgetpuvision/blob/master/issue-files/pwm/Raspberry-Pi-50Hz-5-percent-duty-cycle.txt
  [6]: https://github.com/CharlesCCC/edgetpuvision/blob/master/issue-files/pwm/Coral-Board-PWM-50hz-5-percent-duty-cycle.txt
  [7]: https://coral.withgoogle.com/tutorials/devboard-gpio/