# ToxiPred: A Server for Prediction of Aqueous Toxicity of Small Chemical Molecules in T. pyriformis

ToxiPred is a computational server developed for predicting the aqueous toxicity of small chemical molecules against Tetrahymena pyriformis.

The tool uses Quantitative Structure Toxicity Relationship models to predict the toxicity endpoint pIGC50, which represents the logarithm of 50% growth inhibitory concentration. ToxiPred supports environmental risk assessment and early-stage screening of small chemical compounds.



ToxiPred is a computational server developed for predicting the aqueous toxicity of small chemical molecules against Tetrahymena pyriformis.

The tool uses Quantitative Structure Toxicity Relationship models to predict the toxicity endpoint pIGC50, which represents the logarithm of 50% growth inhibitory concentration. ToxiPred supports environmental risk assessment and early-stage screening of small chemical compounds.


Web Server: https://webs.iiitd.edu.in/raghava/toxipred/



## Citation

Mishra, N. K., Singla, D., Agarwal, S., Open Source Drug Discovery Consortium, and Raghava, G. P. S. ToxiPred: A Server for Prediction of Aqueous Toxicity of Small Chemical Molecules in T. pyriformis. Journal of Translational Toxicology, 1, 21-27, 2014.

https://doi.org/10.1166/jtt.2014.1005

This tool and dataset is also available on Zenodo at https://doi.org/10.5281/zenodo.20152269


## About the Research

Toxicity prediction is an important step in chemical safety assessment because many industrial and environmental chemicals are associated with harmful biological effects. Experimental toxicity testing is costly, time-consuming, and not always feasible for large chemical libraries.

Tetrahymena pyriformis is commonly used as a model organism for studying the environmental toxicity of organic chemicals. ToxiPred was developed to predict aqueous toxicity of small chemical molecules against T. pyriformis using computational descriptors and machine learning methods.

Data Compilation: The study used a large and diverse dataset of 1208 chemical compounds obtained from the ICANN09 aqueous toxicity prediction competition. The dataset included optimized molecular structures and experimentally reported pIGC50 values.

Methodology: ToxiPred uses Quantitative Structure Toxicity Relationship modeling based on molecular descriptors calculated using CDK and V-life software. The models were developed using linear and non-linear statistical methods, including Multiple Linear Regression, Partial Least Squares, and SMO-based machine learning approaches.



## Key Features

### 1. Aqueous Toxicity Prediction

Predictive Modeling: Allows users to submit small chemical molecules and predict their aqueous toxicity against T. pyriformis.

Toxicity Endpoint: The server predicts pIGC50 values, which represent the toxicity potential of the submitted molecule.

Performance: The best hybrid model using selected descriptors from both CDK and V-life achieved R 0.89 and R2 0.79 on the training dataset, and R 0.85 and R2 0.72 on the blind dataset.



### 2. Descriptor-Based QSAR/QSTR Modeling

Molecular Descriptors: The study used molecular descriptors calculated from CDK and V-life software.

CDK Descriptors: CDK provided 178 molecular descriptors, including topological, geometrical, physicochemical, electronic, and molecular property descriptors.

V-life Descriptors: V-life generated around 1002 molecular descriptors, including structural, thermodynamic, electronic, and molecular surface-based descriptors.

Hybrid Descriptor Model: A hybrid model using 17 selected descriptors from both CDK and V-life showed improved performance compared to models developed using descriptors from individual software.



### 3. Integrated Web-Bench

Molecule Drawing: ToxiPred includes a JME molecular editor that allows users to draw chemical molecules directly on the web server.

User-Friendly Interface: The server provides a simple web-based platform for predicting toxicity of small chemical compounds.

Open Computational Framework: The study demonstrated that useful QSTR models can be developed using non-commercial and open-source tools such as CDK, WEKA, RapidMiner, and R.



## Applications

Environmental Risk Assessment: ToxiPred can help estimate the toxicity of small chemical molecules before experimental testing.

Chemical Safety Screening: The tool can be used to screen industrial and environmental chemicals for potential toxic effects.

Drug Discovery: ToxiPred can support early-stage toxicity evaluation of small molecules during drug design and optimization.

QSAR/QSTR Research: The server provides a computational framework for studying relationships between chemical structure and toxicity.

Descriptor-Based Toxicity Analysis: The study helps identify important molecular properties, such as molecular weight and XLogP, that are strongly associated with toxicity.




## Contact and Authors

Prof. Gajendra P. S. Raghava  
Corresponding Author  

Email: raghava@iiitd.ac.in

Department of Computational Biology, Indraprastha Institute of Information Technology (IIIT Delhi), New Delhi, India. 



## Support

ToxiPred was developed with support from the Open Source Drug Discovery foundation, Council of Scientific and Industrial Research, and Department of Biotechnology, Government of India.

The authors also acknowledge the Institute of Microbial Technology, CSIR, Chandigarh, India.
