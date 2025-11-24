# mvi-sp
This semestral project was built during the subject NI-MVI at FIT CTU, Prague.


## About the project
The paper "[Were RNNs All We Needed?](https://arxiv.org/pdf/2410.01201)" recently reignited an interest in RNNs when it comes to comparable performance of recurrent neural networks with recently popular and high use of transformers. The paper is hinting on the possibility of beter usability for longer contexts.

The idea of this semestral project is to build a network based on the concept of minLSTM as described in the paper above and train it to make weather forecasts. In order to do so, the network should be first tested on mock data generated from a simple sinusoid function with a bit of noise added on top.

Afterwards, the model is trained on the weather dataset for one specific city and a hyperparameter of train data window length is discovered through experimentation to classify how far into the past can the model remember and recognize reocurring patterns in the time series' patterns. 

Furthermore, a minGRU network is also imported and trained on the same data to try and achieve similar environment for the training part. In the end, two types of predictions are made using both of these networks.
 
1. **(STATIC)** Using test data to predict the next data point in the time series.
2. **(SLIDING WINDOW)** Using a sliding window, where the model incrementally builds predictions upon previously made predictions. The expectations are that the models' predictions should deviate more, the further the prediction is from the starting prediction, but should still follow the overall data trend.

Both of the mentioned networks are very recently introduced, which makes the topic even more interesting. The main goal is therefore to try these proposed "improvements" to old concepts of RNNs and see if they hold up to the expectations. It is not guaranteed the models will provide a significantly accurate time series predictions.

Imporant addition is a comparison with a model specifically made with predicting time series data, i.e. weather, in mind. It was decided by the author, that TransformerModel from DARTS library will be trained and evaluated in a similar manner to already mentioned minGRU and minLSTM models.

If you feel like learning more about this project, you can read **report.pdf**, which summarizes the project well.

## How to run
You can run this project by downloading **MVI.ipynb** and **weather_prediction_dataset.csv**. Place both files into the same folder and run a run the **MVI.ipynb** in a Jupyter Notebook environment. Afterwards, make sure you have all the nescessarry libraries installed, or install them if the cell with imports returns an error. If there's an issue with the models, check for variable **load_models**. If its set to True, the code tries to load model from a file. Check if the file is present or set the variable to False to create a model from scratch.

Set the parameters according to your liking, train the models and then save them for future imports.

### Requirements needed to run
Requirements regarding package versions could be found in file _requirements.txt_. Note that the earlier versions of the jupyter notebook MVI.ipynb used different versions and may be not replicable exactly 1:1. The package versions are up to date as of the latest commit of MVI.ipynb at the time of this updated readme, which is [THIS COMMIT](https://gitlab.fit.cvut.cz/husekvit/mvi-sp/-/commit/183bb51a0a8812315b6e2aa0f6a31176d5937a8f).

## Weather dataset
For the purposes of training and testing, [this weather dataset](https://github.com/florian-huber/weather_prediction_dataset) is being used, as it is a dataset made for the specific task of machine learning, i.e. the dataset does not need any further preprocessing or heavy manipulation, being very useful in this project as we can focus on the machine learning part more than if we were in need of data preparation. It contains 10 years of measurements from weather stations across 18 cities in Europe. However, not all of the stations have the same amount of features measured. This is not a concern, since only one of the cities will be chosen for the model training and evaluation. Number of cities containing all of the features in the dataset is 5, namely DUSSELDORF, MUENCHEN, DE_BILT, MAASTRICHT and OSLO. In the provided jupyter notebook, **OSLO** is used.


## Authors and acknowledgment
The original idea of this project comes from [Ippocratis D. Saltas](https://ceico.cz/team/researchers/ippocratis-saltas). He supervised the semestral project, providing important rescources and ideas that shaped the project to its current state. I therefore thank him for our reocurring meetings and discussions in the short time that was provided for this semestral project at subject NI-MVI at FIT CTU, Prague.

Author of the minLSTM implementation that largely inspired this work is **axion66** and his repository can be found [here](https://github.com/axion66/minLSTM-implementation/tree/main).

Author of the minGRU implementation is **lucidrains** and his repository can be found [here](https://github.com/lucidrains/minGRU-pytorch)

Weather dataset authors are cited below: 
[1] Klein Tank, A.M.G. and Coauthors, 2002. Daily dataset of 20th-century surface air temperature and precipitation series for the European Climate Assessment. Int. J. of Climatol., 22, 1441-1453. Data and metadata available at http://www.ecad.eu

    Florian Huber, Dafne van Kuppevelt, Peter Steinbach, Colin Sauze, Yang Liu, Berend Weel, "Will the sun shine? – An accessible dataset for teaching machine learning and deep learning", DOI TO BE ADDED!

## License
This project is developed as a semestral work - school project. Is open-source and free to use when the authors are properly cited.

## Project status
In develompent. The core is functional as of current state. minGRU sometimes outperforms TransformerModel, sometimes it is the other way around. Overall, the minGRU performance is good. For the purpose of semestral work, the project is at its end, though it still could be enhanced and worked on in the future, if someone decides to do so.

## IMPORTANT note
In provided Jupyter notebook **MVI.ipynb**, due to issues with training for larger amounts of epochs, not every commited version of jupyter notebook has the "train cell" ran only once. This issue persists.