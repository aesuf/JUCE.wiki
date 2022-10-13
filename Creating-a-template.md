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
*Here we call the function prepare() so it doesn't interfere with preparetoplay.*

**For the reset(), we use the override keyword because as shown in the JUCE documentation:**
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
*This is the Default Constructor for the AudioProcessor Class.*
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

We would also like to call the update() function within the process block, but only when a user has changed a parameter. So, let's set up a ValueTree Listener to *listen* for these changes.

### ValueTree Listener Class

**Looking at the Juce documentation, we can find the implementation of the class:**

![image](https://user-images.githubusercontent.com/56581520/195711457-3518647f-8da7-42d7-81fd-7ba5b1c9ae16.png)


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
*This code allows our AudioProcessor to inherit member functions an capabilities from the ValueTree::Listener class*

Head over to the processor header file and add the following code to the private section:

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

* **isActive** will be used to tell our processor when the plug-in is active.
* **mustUpdateProcessing** will be used to tell our processor when to update the parameters our processor uses. 

Finally,
```C++
void valueTreePropertyChanged (ValueTree& tree, const Identifier& property) override
```
*This function will be called when a property in our valueTree has changed.*

### AudioProcessorValueTreeState

Now we need to create an object for our Value Tree State, and a function to create parameters for the Tree.

**How we are going to add our parameters:**

![image](https://user-images.githubusercontent.com/56581520/195715159-d509ebf8-764b-432e-8a65-f8e0b607531a.png)


Add the following to the public section of the AudioProcessor.h header file:
```C++
    // Store Parameters
    AudioProcessorValueTreeState apvts;
    AudioProcessorValueTreeState::ParameterLayout createParameters();
```

### Initialize and create parameters
Once this is added, we actually have to initialize the object and call our createParameters() function.

We will do this in the default constructor in the AudioProcessor.cpp file, in the initialization section.

*To understand how to initialize the AudioProcessorValueTreeState Object, we can right-click on the class name, and click go to definition.*

**There, we can find the Default Constructor for the class that initializes our parameter layout:**

![image](https://user-images.githubusercontent.com/56581520/195714025-b9330920-b001-4eb5-9b95-2e360b3f6ade.png)

Next, we will add a *listener* the the object:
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
                       ), apvts (*this, nullptr, "Parameters", createParameters()) // [1] Add this code!
#endif
{
    apvts.state.addListener (this); // [2] Add this too!
    init();
}
```

### createParameters() Function

Using the same method as before, use Quick Actions to create a definition for the createParameters() function, which will appear in PluginProcessor.cpp.

*We *

Add the following code:
```C++
AudioProcessorValueTreeState::ParameterLayout PluginTemplateAudioProcessor::createParameters()
{
    std::vector<std::unique_ptr<RangedAudioParameter>> parameters;
    
    return { parameters.begin(), parameters.end() };
}

```
*Creates a vector to hold our parameters, and returns the vector of parameters. *











