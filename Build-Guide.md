# Lotus58 Build Guide

**Note:**
This build guide is an based heavily on the build guide present [here](https://github.com/TweetyDaBird/Lotus58/wiki) and has been made specifically for the group buy conducted at rectangles.store. 

**Warning: Do not connect/disconnect the TRRS cable when the keyboard is connected to the computer or to a power source. This might lead to the keyboard dying.**

# Requirements
### From the Lotus58 Kit
  - 2x PCB
  - 2x Backplate
  - 2x FR4 Plate
  - 58x Hotswap Sockets
  - Standoffs, Screws
  - 2x TRRS Jacks
  - 2x OLED
  - 60x Through hole diodes
### Not from the kit
  - TRRS Cable
  - MicroUSB Cable
  - Switches
  - Keycaps (56x 1u + 2x either 1.25u/1.15u/1u)
### Optional
  - Bumpons (Included in base kit)
  - Rotary Encoder + Knob
  - Underglow LEDs

### Tools
  - Soldering iron + solder (Preferably Kester solder) is a must
  - Tweezers (an ESD safe pair) - optional
  - A computer with QMK Toolbox and VIA installed
  
# Choosing Layouts

Both sides of the keyboard use identical PCBs which are flipped vertically. A layout which is preferred by you can be chosen from the image below. Keep in mind that there can only be one rotary encoder and one OLED per side, and the layout referred to from here on out in the guide will be the one that accomodates both the rotary encoder as well as the OLED.

*Note: In case of wanting to use the layout where there exists an encoder on the slot where the OLED can be placed, the encoder will have to be soldered onto the board before soldering on the microcontroller. Alternatively, it can be soldered on the same side as it is placed, but this is not recommended*

![Possible Layouts](https://raw.githubusercontent.com/4EBOOT/Lotus58/Glow/Glow/Image/layout_variations.png)
*Possible Layouts*


# Building the keyboard

## Build order
The recommended build order is
  1. flash the microcontrollers with the firmware and test the corresponding key pins
  2. solder on all the diodes as well as the controller
  3. test the PCB whether all the pads are working
  4. solder the hotswap sockets
  5. solder the OLED(if planned) and then test if it works
  6. solder the encoder(if planned) and then test if it works
  7. assemble the plate + backplate and screw them together with the standoffs

<strong>Since the PCBs for both sides are identical, please make sure that you mark the PCB in some manner such that you know exactly which side it is supposed to be. </strong> 

----------------
<strong>ONLY RELAVANT IF YOU HAVE ACCIDENTALLY SOLDERED CONTROLLER ONTO THE WRONG SIDE AND CREATED THE SAME HAND KEYBOARD</strong>

In case you have accidentally soldered on controllers such that they are the same side and have not yet soldered the sockets or the OLED on, you can opt to do one of two things:
  - Risky - desolder the controller and resolder it onto the correct location. [insert link for desoldering a pro micro correctly here (i think i need this too) ](#)
  - Safe but scuffed - solder the hotswap sockets correctly, follow instructions on the #oled section to solder the correct pads on the correct side and use the keyboard plateless. THIS MEANS THAT YOU WILL NEED 5PIN SWITCHES. Using the keyboard plateless will also mean finding a different mounting mechanism for the PCB onto the backplate. Doublesided tape is an extremely scuffed way of doing it but it works.
----------------

## Flashing and testing the controller - testing is optional, but recommended

- Connect the microcontroller to the PC using a micro-USB cable.
- Select the firmware in QMK toolbox
- Short out the GND and Reset pins with a tweezer
- Flash the firmware

![Add an image of showing what GND and RST are](#)

Skip this step if you are uncomfortable with shorting slots on the microcontroller(very valid fear to have)
 - Test the following pins by shorting out two pins, one on the right and one on the left with a tweezer while the controller is connected to VIA and check if keypresses are detected

 ![image of pin outs that correspond to the keys](#)

## Testing the PCB

*This requires all the diodes to be soldered in as well as the controller to be installed onto the PCB. This does not require the hotswap sockets to be soldered in. The display can be installed optionally.*

Connect the PCB to the computer through the micro-USB slot on the controller. Use the tweezers to short the pads that will eventually be used to solder on the hotswap sockets. Test all the pads that will eventually be used for any switches. For testing the OLED, make sure that the corresponding pads are bridged correctly, and the OLED should work once connected to the PC. Testing the encoder is recommended after soldering everything on.

## Soldering



### General soldering guide
Before any of this, it is highly recommended that you watch a soldering guide that illustrates soldering properly and shows how a good solder joint should look like, as well as some dos and don'ts while soldering.

Before soldering any component, check below for the section corresponding to the component that you are going to solder, decide the orientation and then begin soldering. Heat up the pad and the component by touching the pad and the component together for 3-4 seconds. Then apply the solder onto the pad - it should melt and form a clean joint. Wait the same amount of time for the joint to cool down before proceeding to do anything else. If a clean joint is not formed, or the components orientation is not upto the mark, heat up the joint again - this should reflow the solder (liquify the joint). When the solder is in this state, move the component around (**MAKE SURE YOU ARE NOT TOUCHING OR KEEPING YOUR HANDS ANYWHERE NEAR EITHER THE PART OF THE COMPONENT THAT IS FORMING THE JOINT OR THE PAD**) or keep it heated so that a clean joint is formed. Remove the soldering iron from the PCB and let the joint cool down fully before moving onto the next one. 

The recommended placement of all the components is on the backside of the PCB, i.e. on the **other** side of the PCB where all the switches will eventaully be placed, so that the PCB sits flush while working on it.

### Common
  <strong> The serial pad on the PCB next to the TRRS jack has to be bridged.</strong> Just apply some solder to the tip while the tip is bridging the pads so that it forms a connection between both pads and then remove the tip so that both pads are connected.

### Diodes

- Bend the stems of the diode on both the sides such that theres 3mm of the stem left on each side of the diode

![add pic here later](https://cdn.shopify.com/s/files/1/0340/4916/3395/files/soontmnewenlarged_11956db5-8735-44ea-9103-404d3e888d0a.png?v=1589835084)
*Diode with stems bent*

- Insert them onto the board such that the side that the black line is on corresponds with the line after the triangle indicating the diode.

![add pic here later](https://cdn.shopify.com/s/files/1/0340/4916/3395/files/soontmnewenlarged_11956db5-8735-44ea-9103-404d3e888d0a.png?v=1589835084)
*Correct diode orientation*

- On the backside, solder both the legs onto the pcb and then clip the excess on both sides

![add pic here later](https://cdn.shopify.com/s/files/1/0340/4916/3395/files/soontmnewenlarged_11956db5-8735-44ea-9103-404d3e888d0a.png?v=1589835084)
*Diode soldered on*

![add pic here later](https://cdn.shopify.com/s/files/1/0340/4916/3395/files/soontmnewenlarged_11956db5-8735-44ea-9103-404d3e888d0a.png?v=1589835084)
*Stems Clipped*



### Controller

<strong>Important: The instructions below are only on how to solder it onto the PCB. Keep in mind that this is an alomst permanent process so please make sure that you are soldering it onto the right side of the PCB. The instructions do not cover how to socket the controller so that it can be easily swapped out </strong>

Install the pins for the controller so that they fit into the row of holes that are within the silkscreen. Solder these on the other side of the PCB. 

While soldering these, it is recommended to solder the pins on the far sides first. Solder the pin on one end, then reflow the solder and press the entire row from the other side of the PCB, making sure that all the pins are flush with the PCB. Repeat this for the pin on the other end of the row. The rest of the pins can be soldered in without the need of reflowing and making sure that the row is flush.

![maybe find/make a video that illustrates this](#)

Once the pins are soldered, fit the controller onto the pins so that it is flush, and solder it onto the pins. Recommended: do the corners first, reflow and make sure it is sitting flush and then proceed to solder all the other joints.

### OLEDs

--------

Only relavant if making a plateless version due to accidentally soldering on the controller on the wrong side
The pads that need to be bridged - which is covered below, are actually the ones on the side which does not have the controller on it. 

--------

If you have decided to go with an OLED, then you will have to bridge the OLED pads on the top side of the PCB. To bridge these pads, just apply some solder to the tip while the tip is bridging the pads so that it forms a connection between both pads and then remove the tip so that both pads are connected.

Place the OLED so that the pins go into the corresponding labeled slots on the PCB and then solder them. While soldering them, while soldering the first pin, reflow the solder and make sure that the OLED is in such a way that it is flush with the PCB, or at least as flush as it can be.


### Rotary Encoder

Clip the two clamps on the sides of the rotary encoder and then place the controller onto the corresponding slot such that the 5 pins go into the correct slots. While soldering the first few pins, reflow and make sure that the encoder sits perfectly flush with the PCB.

## Assembly

- Assuming you have finished soldering everything, fix 3-4 switches onto the switch plate and then place it on top of the PCB such that the switch pins go into the right sockets. Press both the PCB and plate firmly. <strong>Make sure that none of the switch pins are bent while inserting them</strong>

![illsutration for this](#)

- Fit all the other switches onto the keyboard
- Screw the standoffs onto the bottom plate by inserting the screw from the other side of the bottom plate
![illustration for this](#)
- carefully insert the PCB + plate sandwich onto the standoffs and screw them onto the switchplate
- install the keycaps


