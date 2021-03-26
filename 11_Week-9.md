### **(OPTIONAL, STRONGLY ENCOURAGED) Midterm 2nd Iteration**    
Taking class feedback into account, you may submit a second iteration of your midterm project. This is strongly recommended, paying particular attention now to user experience and tweaking as needed.  If submitting, this second iteration will carrying more weight in the overall midterm project grade than the first iteration. Push to GitHub as "Midterm_Final_V2". **Due Monday, 4/5.**    
  
### **Catch up (if needed)**    
Please also take this time to check past assignments and your GitHub repository. Is anything missing? You can receive late credit for past assignments.    
  
### **Gather your Arduino kit and download software**       
Wednesday, 4/7, we will begin to work with Arduino! Be sure to have your kit on hand. Before next class, please download the free Arduino software from: https://www.arduino.cc/en/Main/Software.   

### **RECOMMENDED: If Feeling Dusty on Electronics Concepts**         
* [What is Electricity?](https://learn.sparkfun.com/tutorials/what-is-electricity)    
* [Voltage, Current, Resistance, and Ohm's Law](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)
* [What is a Circuit?](https://learn.sparkfun.com/tutorials/what-is-a-circuit)  
* [What is Electric Power?](https://learn.sparkfun.com/tutorials/electric-power)   
* [Series and Parallel Circuits](https://learn.sparkfun.com/tutorials/series-and-parallel-circuits) 
  
### **Short Study #6: Lighting Up: Switching Addressable LEDs**    
Using your Arduino, create a circuit with a pushbutton and anywhere from 4 to 8 LEDs. 

Create a distinct lighting pattern, triggered by the pushbutton. When the pushbutton is not pressed, the LEDs should remain in an off state. When the pushbutton is pressed and held, we should see the LEDs lighting up in a looping, animated pattern of your own design. In other words, the LED pattern should change over time as the button is held, not simply display an on/off state.  Consider timing using delay(), and the ordering of function calls to the Arduino pins, to vary how the LEDs are driven with voltage over time. 

What is the concept for your lighting pattern?    
  
_Note: After the pushbutton is released, it may take some time to return to the "off state", depending on how long your pattern takes to loop through. This is okay, as long as it returns to off at the end of the loop._  

For class on **Wednesday, 11/7**, push your code to GitHub as SS6_YourTitle, and be prepared to show your completed study at the beginning of class via webcam and screenshare.  
  
/////////////////////////

### **Tutorials for Review**    
_(Move through these tutorials below as needed...)_       
  
**Code referred to in these videos can be found under [week 9](https://github.com/entertainmenttechnology/Corn-MTEC2280-Spring2021/tree/master/week9) in our repo.** 

https://drive.google.com/file/d/1Gp03s7d0nD-1AAz9Lq2kFldbw2sMVcOA/view
[Electronics Overview](https://drive.google.com/file/d/1Gp03s7d0nD-1AAz9Lq2kFldbw2sMVcOA/view)   
[Installing Software and Testing Communication With Your Arduino Board](https://vimeo.com/407970453/c3571a4156)   
[Breadboard Basics](https://vimeo.com/407970751/b491537f06)     
[Wiring and Controlling an LED Circuit](https://vimeo.com/408024003/bb2a2a4325)    
[Breaking Down the Blink Code Example](https://vimeo.com/408033331/71cc5a0096)       
[Wiring and Controlling 2 LEDs- Part A](https://vimeo.com/408034470/7c83cddcb7), [Part B](https://vimeo.com/408034552/440c3e600e)    
[Digital Sensor Overview](https://vimeo.com/408702119/bccc87c569)   
[Using Digital Input with a Pushbutton to Switch an LED](https://vimeo.com/408702247/ae068c9de6) with [Code Breakdown](https://vimeo.com/408702358/3e6fcdad98) and [Wiring Video](https://vimeo.com/408702500/3ca24ad1eb)   
[Pulse Width Modulation Overview](https://vimeo.com/408704000/24143a8ccf)   
[Using PWM to Control an LED](https://vimeo.com/408704094/bd83c816cf)      
  

**Extra Challenge**  
If the above is new or fuzzy, concentrate on reviewing the tutorials above. If well understood, check out this [tutorial](https://learn.sparkfun.com/tutorials/sik-experiment-guide-for-arduino---v32/experiment-4-driving-multiple-leds) for driving 8 LEDs using arrays. Be sure to uncomment the functions to see each of them in action. Modify the code to create your own original patterns. Add a pushbutton to switch patterns on and off.    
  
As another extra challenge, create timers using the millis() function instead of the delay() function, the latter of which causes your board to be less responsive to input. Check out [this example](https://www.arduino.cc/en/Tutorial/BuiltInExamples/BlinkWithoutDelay) for blinking an LED with a timer.    

  
/////////////////////////  
### Inspiration: What Can You Do with Individually Addressable Lights??  
_Examples of Small and Large Scale Art+Design Works:_    
[Jim Campbell](https://youtu.be/4x48aCX1uK8)      
[Raphael Lozano Hemmer](http://www.lozano-hemmer.com/pulse_room.php)  
[Random International](https://vimeo.com/163299818)  
[Jesse Stiles](https://vimeo.com/6780904)  
[Leo Villareal](https://www.youtube.com/watch?v=ML88Lf6D0PE)      
[Leo + San Francisco Bay Bridge](https://youtu.be/kPY5IlxiEYk)  
[Burj Khalifa](https://youtu.be/BE3ZnFJ1u9o)  
