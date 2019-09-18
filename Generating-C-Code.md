### poly-make

poly-make is the tool that will turn the yaml description into c code for projects.

The easiest way to get familiar is to generate a utility. This will create an entire cmake project, and is a good starting point:

If you dont already have a protocol description file, you can generate a sample one:

```bash
poly-make -e
```
<br>
Then use the descriptor file to generate a makefile utility

```bash
poly-make -i sample_protocol.yml -u sample_util
```
<br>
To build/run the generated utility:

```bash
cd sample_util/build
cmake ..
make
./sample_util
```
<br>
If you would rather just create the service code and/or application layer in an existing project you can create just the pieces that you need. 

>You will need to manually add in the backend code from [libPolyPacket](https://github.com/uprev-mrt/libPolyPacket)

```bash
poly-make -i sample_protocol.yml -o . -a
```
* -i is for input file, this will be the YAML file used
* -o is the output directory, this is where the code and documentation will be generated
* -a tells the tool to create an application layer for you. This is just skeleton code with all of the packet handlers and initialization code
* -u specifies a path to create a standalone serial utility for the service

>by default all functions will start with the prefix 'pp'. but the 'prefix' attribute can be used in the YAML to set a different prefix. this allows the use of multiple services/protocols in a single project without conflict
