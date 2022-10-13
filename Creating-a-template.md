# Tutorial: Create a template for any plugin and use the template to create a simple Distortion effect plug-in

https://github.com/musicalentropy

The following template developed by Ivan Cohen, who has developed a number of commercial plugins over the years. 

This tutorial will serve to teach some of the basic concepts to set up any audio plugin for processing. 

## Essential Components of plug-in DSP Processing
![image](https://user-images.githubusercontent.com/56581520/195697102-58f22ff7-3719-4cd2-b03a-5b270d68229b.png)

## Getting Started

### Quick Review

A newly-created audio plug-in project contains two main classes: 
* PluginProcessor handles the audio and MIDI IO and processing logic
* PluginEditor handles any on screen GUI controls or visualisations.

## Creating Template Functions

First, go to the PluginProcessor.h (header file) where we will start to add our first function prototypes.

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
We call the function prepare() so it doesn't interfere with preparetoplay

So the the reset(), we use the override keyword because as shown in the JUCE documentation:
![image](https://user-images.githubusercontent.com/56581520/195703799-7f0c20db-cd75-494a-be32-ac6e0428f0c7.png)

### Easily Create Function Definitions
**You can follow these steps to easily create the definitions for these prototypes:**
1. Highlight the function prototypes
2. Right-Click and select Quick Actions and Refactorings

![image](https://user-images.githubusercontent.com/56581520/195704755-e2c13478-20d3-4d5c-aedb-842b81768a67.png)

3. Select Create Declaration / Defintion

![image](https://user-images.githubusercontent.com/56581520/195705239-980067a5-225f-40fe-a786-0f957a543f87.png)

### Calling Our Functions

Now, we will go to our PluginProcessor.cpp file and look for the following code:
```C++
//==============================================================================
PluginTemplateAudioProcessor::PluginTemplateAudioProcessor()
#ifndef JucePlugin_PreferredChannelConfigurations
     : AudioProcessor (BusesProperties()
                     #if ! JucePlugin_IsMidiEffect
                      #if ! JucePlugin_IsSynth
                       .withInput  ("Input",  AudioChannelSet::stereo(), true)
                      #endif
                       .withOutput ("Output", AudioChannelSet::stereo(), true)
                     #endif
                       )
#endif
{
}
```
This is the Default Constructor for the AudioProcessor Class. 
Inside the Braces { }, add our init() function:
```C++
{
    init();
}

```

Next we need to go to preparetoplay():
![image](https://user-images.githubusercontent.com/56581520/195707983-fb942b2e-c583-4bdd-915f-939ed776684b.png)

Add the following code:
```C++
prepare (sampleRate, samplesPerBlock);
update(); // pass information to our Algorithm
reset(); // Clear Junk Values, etc.
```

We would also like to call the update() function within the process block, but only when a user has changed a parameter. 

### ValueTree Listener Class
Next we would like to implement the juce Value Tree Listener class. 

Head to the top of the Audio Processor header file, and add the following code marked with a **[!!!]**:
```C++
class PluginTemplateAudioProcessor  : public AudioProcessor,
                                      public ValueTree::Listener // [!!!]
{
public:
    //==============================================================================
    PluginTemplateAudioProcessor();
    ~PluginTemplateAudioProcessor();
```
So head over to the processor header file and add the following code to the private section:
```C++
private:
    bool isActive { false };
    bool mustUpdateProcessing { false };
    // Called when user changes a parameter
    void valueTreePropertyChanged (ValueTree& tree, const Identifier& property) override
    {
        mustUpdateProcessing = true;
    }
```
    
Now we need to go to the update() function for when the user actually changes a parameter. 








