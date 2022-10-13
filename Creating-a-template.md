# Tutorial: Create a template for any plugin and use the template to create a simple Distortion effect plug-in

https://github.com/musicalentropy

The following template developed by Ivan Cohen, who has developed a number of commercial plugins over the years. 

This tutorial will serve to teach some of the basic concepts to set up any audio plugin for processing. 

## Essential Components of plug-in DSP Processing
![image](https://user-images.githubusercontent.com/56581520/195697102-58f22ff7-3719-4cd2-b03a-5b270d68229b.png)

## Getting Started

## Quick Review

A newly-created audio plug-in project contains two main classes: 
* PluginProcessor handles the audio and MIDI IO and processing logic
* PluginEditor handles any on screen GUI controls or visualisations.

First, go to the PluginProcessor.h (header file) where we will start to add our first function.

In C++, member functions usually go in the public section of the class. 

Navigate to the bottom of the class and add the following code:

```C++
    //==============================================================================
    
    // Give DSP initial values
    void init();
    
    // Pass sample rate and buffer size to DSP
    void prepare (double sampleRate, int samplesPerBlock);
    
    // Called when user changes parameters
    void update();
    
    // Reset DSP parameters
    void reset() override;
```

So the the reset(), we use the override keyword because as shown in the JUCE documentation:
![image](https://user-images.githubusercontent.com/56581520/195703799-7f0c20db-cd75-494a-be32-ac6e0428f0c7.png)


