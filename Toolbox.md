Here you can find a brief explanation about the scripts contained in the [toolbox](https://github.com/GISIS-UFF/seismic_processing/tree/main/toolbox) repository.

## Managing.py

The _managing.py_ script contains functions that are used by other functions or scripts, such as those located in [examples](https://github.com/GISIS-UFF/seismic_processing/tree/main/examples), to manage the data and its processing. Some functions are used to print warning messages to the screen, while others are designed to really manipulate the data. Brief information about these functions is given in the script itself.

The _import_sgy_file( )_ function imports the _.segy_ data file as a Python object, while the _show_trace_header( )_ function displays the information contained in the data header: the starting position (byte) of the information associated with each keyword, as well as its range of values. The figure below shows the output of this function for the North Sea data (after header edition).

&nbsp;

![fig3c](https://github.com/user-attachments/assets/3f4b0aef-487e-4659-94cc-ca636987f213)
<center>Fig. 1: Output of the show_trace_header( ) function for the North Sea data.</center>

&nbsp;

The _get_keyword_indexes( )_ function generates a list of indexes based on the gather choice: shot (_src_), receiver (_rec_), offset (_off_) or cmp (_cmp_). The list will contain the possible indexes to be accessed when the data is organized in that specific gather. The figure shows the output of the function for the _rec_ option for the Viking Graben data (_get_keyword_indexes(data, key = "rec")_).

&nbsp;

![fig4](https://github.com/user-attachments/assets/1e1a6ca9-00a2-4633-afe6-8980fbbc6821)
<center>Fig. 2: Output of the get_keyword_indexes( ) function for the Viking Graben (North Sea) data.</center>

&nbsp;

Function _get_full_fold_cmps( )_ uses the _get_keyword_indexes( )_ function to generate the index list of CMPs with highest fold value (full fold), that is, the CMPs that are in the most illuminated region. In the figure below, the first line shows the output of the _get_keyword_indexes( )_ function for the _cmp_ option, while the second line shows the output of the _get_full_fold_cmps( )_ function for the same data (North Sea).

&nbsp;

![fig5](https://github.com/user-attachments/assets/5cebd620-02c2-4270-adf4-a47f3c0a229c)
<center>Fig. 3: Output of the get_keyword_indexes( ) (option cmp) and get_full_fold_cmps( ) for the same dataset.</center>

&nbsp;

Header editing can be done using the _edit_trace_header( )_ function, which allows you to change the values ​​of the specified keywords based on their positions (bytes). In the _adjust_mobil_data.py_ script, for example, the keywords _CDP_X_ and _CDP_Y_, whose values ​​are located in bytes 181 and 185, respectively, are calculated and then corrected in the data header (figure below). To better understand how this and the other functions work, you can look at the codes in the [examples](https://github.com/GISIS-UFF/seismic_processing/tree/main/examples) repository. 

&nbsp;

![fig6](https://github.com/user-attachments/assets/f749deca-1cf6-423c-b433-85179e424466)
<center>Fig. 4: Editing North Sea data header information.</center>

## Visualizing.py

The _visualizing.py_ script contains functions that allow visualization of gathers in different domains (shot, receiver, offset and CMP), including a function that shows the difference between two gathers for a specific domain. The code also includes functions that allow the analysis of the data geometry (including the fold map), as well as others for visualizing the amplitude spectrum, the _fk_ Fourier transform and the Radon transform.

Function _gather( )_ allows viewing of data in different domains, with this being specified according to the chosen header keyword: _src_ for shot gather, _rec_ for receiver, _off_ for offset and _cmp_ for CMP gather (default is _src_). To choose specific shots, receivers, offsets or CMPs, it is possible to obtain the indexes associated with each of these options with the _get_keyword_indexes( )_ function. If an index is not specified, the first index is plotted. Specifically for CMP and receiver gathers, the first complete data is plotted. Figure 5 shows the first complete CMP gather for Poland data (_gather(data, key = "cmp")_). Using the _get_full_fold_cmps( )_ function for this dataset, it is possible to verify that the first full fold CMP is the one with index 281. Figure 5 also can be obtained using the function with the specified index: _gather(data, key = "cmp", index = 281)_. In Figure 6, a near offset is plotted for the same data previously used (_gather(data, key = "off", index = 7500)_).

&nbsp;

![cmp_full_Poland](https://github.com/user-attachments/assets/50cf0fc7-8fcb-483c-a677-75e20ffbe7b9)
<center>Fig. 5: First full fold CMP for Poland data.</center>

&nbsp;

![offset_7500_Poland](https://github.com/user-attachments/assets/c606a249-573b-4a93-aeec-ff0d4c673ca7)
<center>Fig. 6: Offset 7500 for the Poland dataset.</center>

&nbsp;

Visualization of the data geometry is possible through the _geometry( )_ function. Just like the previous function, information can be obtained according to a specific header keyword (_src_, _rec_, _off_ or _cmp_, with the default being _src_). Also as in the _gather( )_ function, if an index is not specified, the first index is plotted and, specifically for CMP and receiver gathers, the first complete data is plotted. The syntax _geometry(data)_ plots the first shot gather geometry. 

Figure 7 shows the output of the _geometry( )_ function (option _src_) for the last record in the Poland dataset (_geometry(data, key = "src", index = 1201)_), whose acquisition geometry is split-spread. The complete geometry is shown on the left side, while the local geometry for the specified domain is shown on the right side. The outcome of the function for the last shot on the North Sea dataset (_geometry(data, key = "src", index = 1003)_), with end-on geometry, is shown in Figure 8. As before, the complete geometry is shown on the left, while the local geometry for the specified domain is shown on the right.

&nbsp;

![geom_Poland_src1201](https://github.com/user-attachments/assets/07ed14b8-3aaf-487d-bff0-66b86fef12ee)
<center>Fig. 7: Complete geometry and local geometry for the last record on the Poland dataset.</center>

&nbsp;

![geom_NorthSea_src1003](https://github.com/user-attachments/assets/0f848e0f-5245-46b4-b16f-36e2c3451920)
<center>Fig. 8: Complete geometry and local geometry for the last shot on the Viking Graben data.</center>

&nbsp;

A fold map can be constructed for the specified data using the _fold_geometry( )_ function. Figures 9 and 10 show the fold maps for the Poland and North Sea datasets, respectively. 

&nbsp;

![fold_cmp_281_Poland](https://github.com/user-attachments/assets/d6e59b16-3985-4e45-a844-62c8efcef9f1)
<center>Fig. 9: Fold map for the Poland dataset.</center>

&nbsp;

![fold_cmp_North_Sea](https://github.com/user-attachments/assets/a2b4e204-c5f9-4a95-a623-0dca886df06c)
<center>Fig. 10: Fold map for the North Sea data.</center>

&nbsp;

The _fourier_fx_domain( )_ function allows the user to obtain the amplitude spectra for all traces of a given gather according to a specific header keyword (_key_ parameter). As usual, a common gather can be specified by the _index_ parameter. It also shows the amplitude spectrum  for a given trace, which can be specified by the _trace_number_ parameter. The _fmax_ parameter allows the user to specify a maximum frequency for visualization. In fact, the function works when none of these options are specified (_fourier_fx_domain( )_). In that case, the default is _src_, and an analysis of the first shot gather is plotted. 

Figure 11 shows the results when the function _fourier_fx_domain(data, key = "cmp", trace_number = 30)_ is applied to the Poland data. In this case, the amplitude spectra for all traces in CMP gather 281, the first full fold CMP, are shown. It is also possible to observe that trace number 30 and its amplitude spectra are shown separately.

&nbsp;

![fourier_cmp281_tr30_Poland](https://github.com/user-attachments/assets/70cfad65-a46d-475e-b566-b28e23bb5d89)
<center>Fig. 11: Amplitude spectra for all traces in CMP gather 281 of Poland dataset, with emphasis on the spectrum of trace 30, also shown.</center>

&nbsp;

Data analysis using the _f-k_ transform can be obtained using the _fourier_fk_domain( )_ function. It works in a similar way to the _fourier_fx_domain( )_ function, without the option to specify the trace, since it is a two-dimensional analysis tool. Figura 12 shows the output of the function for the first shot (_index_=3) of the North Sea data (_fourier_fk_domain(data, key = "src")_).

&nbsp;

![shot_3_North_Sea](https://github.com/user-attachments/assets/d1920e45-5e54-4d16-b684-5089d32695e8)
<center>Fig. 12: f_k analysis for the first shot of the Viking Graben dataset.</center>

&nbsp;

[//]: # "Another important analysis tool, the Radon transform, can be obtained with the _radon_transform( )_function. The _key_ and _index_parameters work as in the previous transforms, but there are other optional parameters such as _style_, which specifies the type of transform (_linear_, _parabolic_ and _hyperbolic_), and _vmin_ and _vmax_, which specify the minimum and maximun velocities." 

&nbsp;

[//]: # "<center>Fig. 13: .</center>"

[//]: # "The _difference( )_ function plots the difference between prestack gathers according to a specific header keyword (_src_, _rec_, _off_ or _cmp_, with the default being _src_). As in the case of other functions, the _index_ parameter selects a common gather and, if it is not present, the first index for the specified header keyword is plotted (for _cmp_ and _rec_ gathers, the first complete data is plotted). This This function is particularly useful for comparing a gather before and after a filter has been applied. For this reason, we will see examples when filter-related functions are discussed."
