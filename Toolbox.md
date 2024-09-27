Here you will find a brief explanation about the scripts contained in the [toolbox](https://github.com/GISIS-UFF/seismic_processing/tree/main/toolbox) repository.

## Managing.py

The _managing.py_ script contains functions that are used by other scripts, such as those located in [examples](). Some functions are used to print warning messages to the screen, while others are designed to manipulate the data. Brief information about the functions is given in the script itself.

The _import_sgy_file( )_ function imports the _.segy_ data file as a Python object, while the _show_trace_header( )_ function displays the information contained in the data header: the starting position (byte) of each keyword, as well as its range. The figure below shows the output of this function for the North Sea data (before header edition).

![fig3](https://github.com/user-attachments/assets/d6610181-8a6c-4250-824c-c5f126d00e4a)

The keyword_indexes() function generates a list of indexes based on the choice of gather type: shot (src), receiver (rec), offset (off) and cmp (cmp). The list will contain the possible indexes to be accessed when the data is organized in that specific gather. The figure shows the output of the function for the "rec" option for the Viking Graben data.

Header editing can be done using the edit_trace_header( ) function, which allows you to change the values ​​of the specified keywords based on their positions (bytes).

