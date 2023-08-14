The philosophy behind TROPoe is that most users will configure the retrieval for a given site once, and then process a large amount of data with it.  Thus, we wanted to make this processing mode as easy as possible, which is why both the input date and the prior file is passed in with the command line.  The other parameters which are used to configure the retrieval are set in the VIP file.

## Command line arguments

The command line arguments are the date, VIP file, prior file, the start / end hours (which are usually 0 and 24, respectively, for most users), verbose (which is usually set to 1 for minimal noise; the other values are used to help debug things), and the name of the container image to run.  The prior file is given via the command line as the user may decide to use seasonal a priori information, as in many locations the mean conditions during the winter are markedly different than during the summer. 

Note that if the end hour is smaller than or equal to the start hour, the retrieval will perform a single retrieval (i.e., for one observation time) at the start hour.  This can be very handy when the user would like to perform a retrieval to compare against another observation (e.g., a collocated radiosonde profile).

## VIP file – high level overview

The Variable Input Parameter (VIP) file sets the configuration of the retrieval.  We use a series of key-value pairs within the code, each of which is set to a default value.  The VIP file allows the user to overwrite the values of these keys, and thus change the default behavior of the retrieval.  There are a certain number of entries that must be in every VIP file; for example, the path to the data used in the retrieval is absolutely required otherwise the code will not be able to find the input data!  We have grouped these key-value pairs into two groups: the basic group and the experimental group.  For most users, only the basic group are needed.  For advanced users, keywords in the experimental group might be changed (although we highly recommend you communicate with the TROPoe authors before you use these experimental keywords). 

The VIP keywords are organized in “blocks”.  For example, there are 18 VIP entries associated with the IRS (7 of which are considered basic and the other 11 experimental), and 12 VIP entries for a zenith-pointed MWR.  Many MWRs also collect data at off-zenith angles (i.e., elevation scans), and these data can be included in the retrieval using another VIP keyword block.
