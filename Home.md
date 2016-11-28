`
treelights.ino  


1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
int r = D0; //red strip
int g = D1; //green strip
int w = D2; //white/yellow strip
int led1 = D7; //onboard led
int Ai = A2; //where I am reading the audio input from; a subwoofer line out channel on my receiver. 
int musicTrigger = D3; //the on/off for the loop if using a mosfet
void setup()
{
   
   pinMode(r, OUTPUT);
   pinMode(g, OUTPUT);
   pinMode(w, OUTPUT);
   pinMode(musicTrigger, OUTPUT);
  
   pinMode(led1, OUTPUT);
   
   pinMode(Ai, INPUT);
   
   
   Particle.subscribe("simple",simpleLights); //solid lights
   Particle.subscribe("music",musicLights); //lights reacting to music via line out subwoofer channel on receiver
   //both of those have an IFTTT on/off recipe
   
   
   analogWrite(r, 0); //starts in off mode whenever photon restarts or is flashed
   analogWrite(g, 0);
   analogWrite(w, 0);
   digitalWrite(led1, LOW);
   
   digitalWrite(musicTrigger, LOW);
   
}
void loop()   // this is what I want to get into a function to turn on and off. As is, it just is always on. If I use the while loop it stays off until the trigger is 1, then times out.
Code verified! Great work.  `
