Here you can find a brief explanation about the scripts contained in the [toolbox](https://github.com/GISIS-UFF/seismic_processing/tree/main/toolbox) repository.

## Managing.py

The _managing.py_ script contains functions that are used by other functions or scripts, such as those located in [examples](https://github.com/GISIS-UFF/seismic_processing/tree/main/examples), to manage the data and its processing. Some functions are used to print warning messages to the screen, while others are designed to really manipulate the data. Brief information about these functions is given in the script itself.

The _import_sgy_file( )_ function imports the _.segy_ data file as a Python object, while the _show_trace_header( )_ function displays the information contained in the data header: the starting position (byte) of the information associated with each keyword, as well as its range of values. The figure below shows the output of this function for the North Sea data (before header edition).

![fig3c](https://github.com/user-attachments/assets/6ac8361f-1bb6-4e89-9591-eb85cb5dda93)

The _get_keyword_indexes( )_ function generates a list of indexes based on the gather choice: shot (_src_), receiver (_rec_), offset (_off_) or cmp (_cmp_). The list will contain the possible indexes to be accessed when the data is organized in that specific gather. The figure shows the output of the function for the _rec_ option for the Viking Graben data.

![fig4](https://github.com/user-attachments/assets/f5b13bfc-6409-4711-9bd1-f0664da6a61b)

Function _get_full_fold_cmps( )_ uses the _get_keyword_indexes( )_ function to generate the index list of _CMPs_ with highest fold value (full fold), that is, the _CMPs_ that are in the most illuminated region. In the figure below, the first line shows the output of the _get_keyword_indexes( )_ function for the _cmp_ option, while the second line shows the output of the _get_full_fold_cmps( )_ function for the same data (North Sea).

![fig5](https://github.com/user-attachments/assets/6110f5f5-9022-4579-b3d3-255c342f5dfa)

Header editing can be done using the _edit_trace_header( )_ function, which allows you to change the values ​​of the specified keywords based on their positions (bytes). In the _adjust_mobil_data.py_ script, for example, the keywords _CDP_X_ and _CDP_Y_, whose values ​​are located in bytes 181 and 185, respectively, are calculated and then corrected in the data header (figure below). To better understand how this and the other functions work, you can look at the codes in the [examples](https://github.com/GISIS-UFF/seismic_processing/tree/main/examples) repository. 

![fig6](https://github.com/user-attachments/assets/2f1b795b-7b79-4549-b334-61cceb0586cc)

## Visualizing.py

The _visualizing.py_ script contains functions that allow visualization of gathers in different domains (source, receiver, offset and CMP), including a function that shows the difference between two gathers for a specific domain. The code also includes functions that allow visualization of the data geometry (including a fold map), as well as others for analyzing the amplitude spectrum, the _fk_ Fourier transform and the Radon transform.
