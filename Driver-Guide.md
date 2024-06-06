# Pyscan Driver Guide

## What are drivers?
Drivers are classes designed to connect with specific instruments. They generally include an instrument parameter that is used by pyvisa to connect to the target instrument, attributes (or properties) including instrument settings that are controlled or measured as variables in or outputs of experiments, and methods that can be called to perform specific functions.

## Using a Driver
Select the driver you want to use. Is it a pyvisa or a serial driver? Depending on this, they behave a little differently.

### Using Pyvisa Drivers
*placeholder*

### Using Serial Drivers
*placeholder*

## How to Make a Driver

### Identify the Driver Type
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
Each of these sections are to be separated with new lines and follow a standard format and be separated with new lines. following the keithley2260b.py driver which is representative of how doc strings should be formatted.
\
\
A proper doc string is formatted as follows:
```class yourNewDriver(InstrumentDriver):
    '''
    Class to <describe it here>...
    <more description (optional)> ....




Note: after every parameter, attribute, and method the contents are indented. Also, the "Attributes" header is followed by a line of 10 dashes which is followed by a secondary header "(Properties)". Please follow this formatting for your driver to be properly parsed on our read the docs page. Improperly formatted doc strings with fail our auto test driver tests.

### Making a Serial Driver
*placeholder*






