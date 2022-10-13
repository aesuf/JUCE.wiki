# Tutorial: Create a template for any plugin and use the template to create a simple Distortion effect plug-in

https://github.com/musicalentropy

The following template developed by Ivan Cohen, who has developed a number of commercial plugins over the years. 

This tutorial will serve to teach some of the basic concepts to set up any audio plugin for processing. 

## Essential Components of plug-in DSP Processing
![image](https://user-images.githubusercontent.com/56581520/195697102-58f22ff7-3719-4cd2-b03a-5b270d68229b.png)

## Getting Started

## Quick Review

A newly-created audio plug-in project contains two main classes: 
* PluginProcessor handles the audio and MIDI IO and processing logic, and 

* * PluginEditor handles any on screen GUI controls or visualisations.
