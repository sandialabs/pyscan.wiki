# Pyscan Driver Guide

## What are drivers?
Drivers are classes designed to connect with specific instruments. There are 3 main components of driver classes that enable us to interface with instruments, design experiments, and run them efficiently:
1. An instrument parameter that is used to connect to the target instrument.
2. Attributes (or properties) including instrument settings that are controlled or measured as variables in, or outputs of, experiments.
3. Methods that can be called to perform specific functions.

>If a driver doesn't already exist, you can [make your own.](https://github.com/sandialabs/pyscan/wiki/Driver-Guide#how-to-make-a-driver)

## Using a Driver
Select the driver you want to use. Is it a PyVISA or a serial driver? Depending on this, they behave differently.

### Using PyVISA Drivers
To use a PyVISA driver, first import the following packages:
```
import pyscan as ps
from pyvisa import ResourceManager, VisaIOError
```

#### Identifying and Initializing
Next, we want to set up and call on the resource manager to see what instruments are connected to our device. This can be done with the following code:
```
rm = ResourceManager()
rs = rm.list_resources()
print(rs)
```
This will provide a tuple of the available resources (or connected instruments); however, it may be difficult to identify the instrument you are looking for. Many instruments include the ability to query their I.D. by adding the following code or similar:
```
for r in rs:
    # Connect to the instrument
    res = rm.open_resource(r)
    try:
        # Try to query the I.D. of the instrument
        name = res.query('*IDN?')
        # If found, print the resource as well as the I.D.
        print(r, name)
    except VisaIOError:
        pass
    # Important. Close the connection.
    res.close()
```
This may help to identify the instrument you are looking for if you have more than one connected; however, if one has an open connection it may inhibit the ability to query the I.D.'s of other drivers. In this case, you may want to include an if statement to skip these drivers in the for loop above. An example of this is:
```
if r == 'ASRL3::INSTR': continue
```
An example output may look something like this:
```
GPIB0::1::INSTR KEITHLEY INSTRUMENTS INC.,MODEL 2401,4317063,A01 Aug 25 2011 12:57:43/A02  /V/M

GPIB0::8::INSTR Stanford_Research_Systems,SR830,s/n86813,ver1.07 

GPIB0::16::INSTR StanfordResearchSystems,SR620,06481,1.48

GPIB0::30::INSTR Agilent Technologies,33522B,MY57802503,4.00-1.19-2.00-58-00
```
Once you have identified the instruments and know which one you want to connect to, you can select it using a unique identifier within the name (or resource r) and create a new instance of the driver. A complete example for how we do this to connect with the Stanford830 is:
```
rm = ResourceManager()

rs = rm.list_resources()

for r in rs:
    if r == 'ASRL3::INSTR': continue
    res = rm.open_resource(r)
    try:      
        name = res.query('*IDN?')
        if 'SR830' in name:
            print(r, name)
            break
    except VisaIOError:
        pass
    res.close()

srs830 = ps.Stanford830(res)
```
PyVISA drivers automatically inherit from InstrumentDriver, a pyscan class that standardizes how PyVISA drivers are initialized and includes valuable methods for using drivers, extracting data from them, setting up experiments, and ensuring that driver meta data will be saved.

Learn more about instrument driver here:
https://pyscan.readthedocs.io/en/latest/api/drivers.html#pyscan.drivers.instrument_driver.InstrumentDriver

#### Reading, Writing, and Calling Methods
To understand what parameters, properties, and methods the driver currently supports, first reference the doc string by querying the driver with a question mark like so:
```
srs830?
```
This can also be done for instrument parameters, attributes, and methods, such as for the attribute `phase`. To get the doc string for attributes is the same but now referencing the specific property of interest:
```
srs830.phase?
```
To understand drivers and their components, doc strings are your best friend.
\
\
Parameters:\
Parameters are the inputs (required) for initializing the driver. Generally, this will be the pyvisa class, visa string, or an instantiated instrument.
\
\
Attributes/Properties:\
Attributes are the properties of the instrument that can be queried and/or written.
\
Read-only properties can be read by simply calling the property `srs830.phase` or `srs830._phase` but cannot be written to. 
\
Write-only properties can be written by declaring the property equal to your target change `srs830.phase = 30` but cannot be read. 
\
Read and write properties can be read and written to in the same way, but without the exclusive restriction.
\
\
Methods:\
Methods can be called in the same manner as parameters, but may include unique inputs. Please reference the doc strings to understand what inputs are required to call each method.

#### Automating Experiments with Drivers
Please see our demo notebooks to see how you can run your experiments automatically and control multiple devices simultaneously. You would simply replace the devices listed with your own. For example, in the first demo notebook you could replace:
```
devices.v1 = ps.TestVoltage()
```
with
```
devices.srs830 = ps.Stanford830(res)
```
etc. From there you can control the parameters to your liking for your experiment.

### Using Serial Drivers
*placeholder*

## How to Make a Driver
Is the driver you are trying to make a pyvisa driver, or a serial driver? Identify this first and proceed with the corresponding section.

### Making a Pyvisa Driver
Pyvisa drivers are classes that inherit from the InstrumentDriver class found in pyscan/drivers/instrument_driver.py file, so the first thing to do is to import Instrument driver:
\
`from pyscan.drivers.instrument_driver import InstrumentDriver`
\
\
Then name and create your new class to inherit from InstrumentDriver:
\
`class yourNewDriver(InstrumentDriver):`

#### Doc Strings
Include a doc string for your driver as the first lines in your new class. The doc string should begin with a description of the new driver class. Doc strings account for all `Parameters`, `Attributes`, and `Methods`.
\
Each of these sections are to be separated by new lines and follow our standard format as well as syntax closely.
\
\
A proper doc string is formatted as follows:
```
class yourNewDriver(InstrumentDriver):
    '''
    Class to <describe it here>...
    <more description (optional)> ....

    Parameters
    ----------
    instrument :
        Visa string or an instantiated instrument (return value from
        :func:`.new_instrument`)

    Attributes
    ----------
    (Properties)
    prop1 : int
        <prop1 description>
    prop2 : str
        <prop2 description>
    prop3 : <return type>
        <prop3 description>

    Methods
    -------
    method1()
        <method1 description>
    method2()
        <method2 description>
    '''

    def __init__(self, instrument, debug=False):
```
\
To see a representative example of a properly formatted doc string complete and in action please reference the [Keithley2260B](https://github.com/sandialabs/pyscan/blob/main/pyscan/drivers/keithley2260b.py) driver (found in pyscan/drivers/keithley2260b.py).
\
\
Note: 

1. All lines are indented by 4 spaces to match the contents of the class, and after every parameter, attribute, or method the corresponding contents are indented by 4 more spaces.

2. Primary headers are followed by a line of dashes equal to the number of letters in the header. In the case of attributes, this is followed by a secondary header `(Properties)`. 

>Please follow this formatting for your driver to be properly parsed on our read the docs page. Improperly formatted doc strings will fail our auto test driver tests.

### Making a Serial Driver
*placeholder*






