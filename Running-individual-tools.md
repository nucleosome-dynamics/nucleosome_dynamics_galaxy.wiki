Once you have all your data at the Galaxy server (read the [previous section](https://github.com/nucleosome-dynamics/nucleosome_dynamics_galaxy/wiki/Get-Data) to learn how to do so)  you are ready to run Nucleosome Dynamics tools.
Before running any analysis, first thing to do is convert your BAM files into RData using the tool *readBAM*.

**READ MNase-SEQ BAM**

1. Select Nucleosome Dynamics and click on readBAM from the toolbar at the left side.

![READBAM SELECTED](https://user-images.githubusercontent.com/46711290/56885757-87924380-6a6d-11e9-981c-95138dce4650.png)

2. Select files and the parameters that you want to apply:
* MNase-seq / ATAC-seq BAM file : Choose the BAM file you just imported in your history
* Type : Select the type of library, "Paired" or "Single".

Execute the tool and wait while the process runs. The job will be shown at your history. Force "refresh"  to update the history items to make sure the output is displayed. 

![refresh history](https://user-images.githubusercontent.com/46711290/56804371-ca61da80-6825-11e9-97d9-10ad5cf912ab.png)

Your output file is on RData format. Now, you can run any other analyses, like NucleR, for calling nucleosome positions from your reads coverage . Here there is one example, about how to run NucleR.

**RUN NucleR FOR NUCLEOSOME POSITIONING**

1. Select NucleR tool from the tool's left menu in the 'Nucleosome Dynamics' section.
2. Select the files you want to analyze and parameters to execute the tool. You can either keep the default parameters, or enter new ones

![nucleR](https://user-images.githubusercontent.com/46711290/56883600-73e3de80-6a67-11e9-8045-5a979bd5c447.png)

:information_source: Learn more about each of the arguments for NucleR at the [usage section](https://github.com/nucleosome-dynamics/nucleosome_dynamics#usage_nucleR)

3. After the execution, a GFF named "NR__<yourInput>.gff" will be shown at history. The GFF will be displayed clicking on the *eye icon*.

![nucleR_eye](https://user-images.githubusercontent.com/46711290/56947499-ac4df000-6b2d-11e9-9f1b-8b8c8686a9a9.png)

:information_source: Learn more about each the GFF annotations for NucleR at the [results section] [](https://github.com/nucleosome-dynamics/nucleosome_dynamics#nucleR)

**RUN OTHER ANALYSES TOOLS**

From GF you can run blabla
* NFR
*...
