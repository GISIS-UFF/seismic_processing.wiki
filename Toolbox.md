Here you can find a brief explanation about the scripts contained in the [toolbox](https://github.com/GISIS-UFF/seismic_processing/tree/main/toolbox) repository.

## Managing.py

The _managing.py_ script contains functions that are used by other functions or scripts, such as those located in [examples](https://github.com/GISIS-UFF/seismic_processing/tree/main/examples), to manage the data and its processing. Some functions are used to print warning messages to the screen, while others are designed to really manipulate the data. Brief information about these functions is given in the script itself.

The _import_sgy_file( )_ function imports the _.segy_ data file as a Python object, while the _show_trace_header( )_ function displays the information contained in the data header: the starting position (byte) of the information associated with each keyword, as well as its range of values. The figure below shows the output of this function for the North Sea data (before header edition).

![fig3b](https://github.com/user-attachments/assets/622b5583-089c-459f-9e96-8a750f02e171)

The _get_keyword_indexes( )_ function generates a list of indexes based on the gather choice: shot (_src_), receiver (_rec_), offset (_off_) or cmp (_cmp_). The list will contain the possible indexes to be accessed when the data is organized in that specific gather. The figure shows the output of the function for the _rec_ option for the Viking Graben data.

![fig5](https://github.com/user-attachments/assets/e3d849f7-9cfd-4649-ba4c-0390e7ac93ba)

Header editing can be done using the _edit_trace_header( )_ function, which allows you to change the values ​​of the specified keywords based on their positions (bytes).

