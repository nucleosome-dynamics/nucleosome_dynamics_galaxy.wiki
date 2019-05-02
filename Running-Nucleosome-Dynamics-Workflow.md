Nucleosome Dynamics tools are inter-operable parts that conforms a complete analysis pipeline. With Galaxy, you can combine these tools to create the analysis pipeline that better suits your needs.

At ELIXIR-ES galaxy server, a complete workflow running 'Nucleosome Dynamics' tool and the rest of nucleosome-related analyses is offered. The primary data is the pair of MNase-seq datasets to be compared (BAM format). For each, the nucleosome caller will be execute, and the resulting nucleosome positions will feed into 'Nucleosome Dynamics'. Additionally, the rest of the toolkit analyses and statistics will be computed. 

![image](https://user-images.githubusercontent.com/46711290/56889491-bcef5f00-6a76-11e9-837d-ec5d6bed9f91.png)

## RUNNING NUCLEOSOME DYNAMICS WORKFLOW

1. Select *Nucleosome Dynamics Workflow* from the toolbar at the left side. 

![select workflow](https://user-images.githubusercontent.com/46711290/56889800-bdd4c080-6a77-11e9-8a60-1668a326a74e.png)

> Before running any workflow, remember that you need to be logged. If not, you won't have access to published workflows or generate a new one.

2. Configure the workflow by setting the input file and the arguments for each workflow step.

At step 1 and 2 (readBAM tool), your MNase-seq reads are to be selected. Make sure you have them imported in your history (read the [previous section](https://github.com/nucleosome-dynamics/nucleosome_dynamics_galaxy/wiki/Get-Data) to learn how to do so). Also notice that the type of library (paired/single) is one of the arguments to be filled in. Check the rest of the steps to make sure that the argument's default values are fine for your run. Finally, click 'Run Workflow'.

![run workflow ](https://user-images.githubusercontent.com/46711290/56890127-e1e4d180-6a78-11e9-966d-7690d68f97ca.png)

:information_source: Learn more about each of the arguments for the analyses at the [usage section](https://github.com/nucleosome-dynamics/nucleosome_dynamics#Usage)

3. Along the execution, the outputs of all the analyses will be progressively added to your history as the step executions are completed.

Force "refresh" to update the history items to make sure the outputs are displayed. 

![refresh history](https://user-images.githubusercontent.com/46711290/56804371-ca61da80-6825-11e9-97d9-10ad5cf912ab.png)

The list of expected files are:
* nucleR
   * 2: NR__.gff
![running wf](https://user-images.githubusercontent.com/46711290/57066781-78113580-6ccd-11e9-8a3e-ecbef82763ef.png)

:information_source: Learn more about each of the results at the  [results section](https://github.com/nucleosome-dynamics/nucleosome_dynamics#Results)
