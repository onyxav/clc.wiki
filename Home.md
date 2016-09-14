Welcome to the clc wiki!


Conversation opened. 1 read message.


Skip to content
Using Onyx AudioVisual Mail with screen readers
9
Search


bbeale@onyxeng.com 


Mail
COMPOSE
Labels
Inbox (9,672)
Starred
Chats
Sent Mail
Drafts (114)
All Mail
Spam (1,498)
Trash
Categories
CBRF
Finance/American Express (147)
Finance/Paypal (4)
inbox (28,609)
IT and Comm (2)
Marketing/General (3)
Partners/Industry Associations (609)
Partners/Newcomm (31)
Partners/RGB Spectrum (30)
PARTNERS/Smart (26)
Personal
Sent Messages (2)
Service Requests (4)
Shipping Notices (1,060)
Sync
Training
More 
Hangouts

 



Brandon Beale
 
Email: BBeale@onyxeng.com
 
Company Main: 800-766-2715
Direct: 412-370-5310

There are several methods of controlling the direct dimming of line voltage loads. Common methods include Forward and Reverse Phase Control, and less common methods of Center Notch, Sine Wave Modulated, and DC Dimming. Forward Phase phase control uses a dimmer that chops each half cycle of the power sine wave. Power is off during the initial part of each half cycle and then turns on. Extending the period of time that the power is off during the half cycle results in a lower power output to the load. Shortening the off period results in higher power output to the load. This method is also referred to as Leading Edge dimming because the turn on edge leads the voltage being applied to the load. Residential grade, low­cost dimmers use forward phase control. There may be lack of symmetry between the positive and negative cycles that can introduce DC voltage levels into the load. Lack of filter chokes results in a fast rise time of voltage to the load (causing premature lamp failure and dimmer humm.) For these reasons, residential dimmers are used mainly for incandescent lighting. They are unsuitable for controlling the input of inductive transformer or There are three main technologies that are used to produce forward phase dimming signals: the Triac and Choke, Dual SCR and Choke, and Gate Controlled Semiconductors (IGBT). Triac and Choke In a Triac and Choke based dimmer, a single semiconductor acts as a switch, controlling both positive and negative half cycles. An inductor (choke) slows the rise time of the voltage. In the event of triac failure, the triac typically fails on both the negative and half cycles simultaneously, preventing output of DC voltage in failure mode. This helps to protect magnetic loads in failure mode. Dual SCR and Choke The Dual SCR and Choke method uses two semiconductors. One semiconductor controls the positive half cycle while the other controls the negative half cycle. A choke controls the rise time of the voltage during the transition. This design is cost effective as well as simplifies the thermal design of the dimmer; however, in the event of a failure, if one SCR fails before the other, a DC output voltage will result. Page 1 of 4
Page 2 of 4Magnetic loads will experience significant overheating in this failure mode. Gate Controlled Semiconductors When used in dimming, Gate Controlled Semiconductors perform the duties of switching on the load and controlling the rise time, removing the need for the choke. Like SCR dimming, this design often uses two semiconductors, usually FETs or IGBTs, to control the negative and positive half cycles. The control circuit requirements are more complex. Most devices on the market have the ability of detecting the failure of one of the semiconductors, protecting magnetic transformer loads. As switching and rise time are both controlled in the semiconductor, heat is a concern. Gate controlled dimmers are usually fan cooled to prevent overheating. Ballast loads such as Magnetic Low­Voltage, some LED and neon/cold cathode or capacitive loads require Electronic Low­Voltage. Professional grade architectural dimming systems ensure slow rise times and symmetrical positive and negative half cycles by introducing large tedricoil filter chokes and edge control components. Slow rise times filter large current or voltage spikes that can negatively impact Electronic Low­Voltage loads. Slow rise times may also assist with acoustical noise suppression of some load types. Architectural dimming systems tend to be physically larger than residential or commercial grade wall box dimmers and dissipate more heat. Reverse Phase Dimming Reverse Phase Control Like Forward Phase control, Reverse Phase control chops the half cycle of the power sine wave, however with reverse phase control, power is on during the initial part of each half cycle and then is cut off, also known as trailing edge dimming. Dimmers that use this technique have a smooth turn and less noise. Power is switched on at the zero cross point rather than at the peak of the voltage waveform, minimizing voltage spikes that can occur. This is ideal for use with most ELV (electronic low­voltage transformers, popular with LED accent lighting and other low wattage LED loads.) The slow rise can helps in cutting the noise in incandescent dimming applications where noise is a significant concern (theater, boardroom, studios ). This dimmer type is not compatible with inductive loads that need magnetic transformers. They don't react well to the quick interruption of sine wave. Reverse phase control dimmers usually use Gate Controlled Semiconductor technologies but can be SCR. Page 2 of 4
Page 3 of 4Mid­wave “Center Notch” Dimming Center Notch Dimming is a specialized, 3­wire fluorescent control method that is not commonly practiced. The dimmer provides power to the load in the center of each half cycle, switching off at the start and at the end. This technique eliminates some changes in ballast voltage thresholds and line noise and can mess with a three­wire ballast so it shouldn't be confused with 3 wire control. Sine Wave Dimming Sine Wave dimmers convert power from the mains (line) voltage into a sine wave with a reduced voltage. The reduced voltage is constantly supplied with no interruptions. The dimmer accomplishes this by converting the incoming AC supply through Pulse Width Modulation (PWM) to the desired voltage. Pulse The duration or duty cycle of the pulse determines the resulting output. The high­frequency switching signal is then filtered into a new sine wave with the desired magnitude and no interruptions. Sine Wave Dimmers are significantly more complex and as a result are significantly more expensive. They are used mainly for specialized, high­end dimming of directly powered or transformer fed lighting loads. They are not usually used for ballasted lamps as the ballasts and lamps may not be compatible with the reduced voltage output. Sine wave dimmers are relatively quiet and have some programming control of rise times. 0­10v Dimming 0­10V dimming or “4­wire dimming” uses an analog, low­voltage signal to adjust the dim level of the attached load. 0­10v is used in many load types, fluorescent and L.E.D. Wiring consists of the switched high­voltage circuit wiring and a secondary set of low­voltage control wires, which connect the ballasts to the dimmer control. Ballast manufacturers may state that low­voltage wiring can be “class 1 “or ”class 2”, most device manufacturers treat the 0­10V wiring as Class 2 low­voltage signals. IEC60929 states that the 0­10V ballasts source the required power to the dimmer control. It also specifies that voltage mapping consist of 1V at the lowest light output and 10V the highest output. The IEC standard outlines 0­10v however many manufacturers don’t recognize the standard. This is especially true in the LED fixtures with TONS of fixtures being imported from manufacturers globally. That said voltage mapping varies from manufacturer to manufacturer. Some manufacturers expect 0­10V or 1­10V ranges where the lowest voltage indicates the lowest output level and the highest level indicates the brightest output. Other manufacturers Page 3 of 4
Page 4 of 4may use a 10­1V or 10­0V where the highest level indicates the lowest output level while the lowest level indicates the highest output level. D.A.L.I. The DALI (Digital Addressable Lighting Interface) is digital dimming control protocol is an open source protocol defined by the DALI standard. Wiring topology is simplified as up to 64 ballasts may be wired to the same control wire pair. Light sources wired to the same control pair may be separately controlled by commanding their long or short addresses and control group. Long address is a hexidecial address 00000 and ffffff, when assigned truly randomly addresses over 64 fixtures there is statistically less than 0.0001% chance of duplicating addresses. Short address can be assigned between 0­63 with 64 reserved, Light sources can be assigned to up to 16 groups so that they respond to a single command issued to the group address. This protocol uses bi­directional communication between the light source and the dimmer allowing for power monitoring, lamp and ballast failure reporting and emergency lighting tests. The advantage of using broadcast DALI over the 0­10V method is that DALI is far less subject to voltage drop over long wire runs. 