# Machine Learning 

## Semantic Analysis Engine

The semantic analysis engine allows you to do quick analysis on semantics of written text.
It is based on the StanfordCoreNLP framework, which you explore here: https://stanfordnlp.github.io/CoreNLP/index.html.
This tool is exposed in the Grasshopper UI thorough the package `MachineLearning_Engine`. To use it, get the <a href="https://github.com/BuroHappoldEngineering/Grasshopper_Toolkit">_Grasshopper_Toolkit_</a>, and use the <a href="http://cchub.burohappold.com/">_wheel_</a> to know what you need to install it.


### FAQ
1. > ***Q:*** I receive the error:<br>   `1. Solution exception:Could not load file or assembly 'stanford-corenlp-3.8.0, Version=3.8.0.0, Culture=neutral, PublicKeyToken=null' or one of its dependencies. The system cannot find the file specified`<br>
What should I do?<br>
   ***A:*** Download the <a href="https://stanfordnlp.github.io/CoreNLP/index.html#download">Stanford CoreNLP – Natural language software</a>. Unzip it, and copy the file `stanford-corenlp-3.8.0-models.jar` to the directory `C:\Users\YOURUSERNAME\AppData\Roaming\BHoM`. Rename it to `stanford-corenlp-3.8.0`. Restart Rhino.<br>
2. > ***Q:*** I do not know what to input in `Property` field of the Grasshopper component. <br>
How can I extract a value?<br>
   ***A:*** To extract the sentiment of the sentence, just input `sentiment` or `sentimentValue`. To explore additional properties you can browse annotators <a href="https://stanfordnlp.github.io/CoreNLP/annotators.html">here</a>.
