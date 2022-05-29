# Microservice Overview

Our application is structured into three microservices:

![](https://github.com/fayepsr/ase/blob/main/wiki_images/microservices.png)

## React Frontend
Can be found here: https://github.com/fayepsr/ase/tree/main/src/src_react

Demos the functionalities of our API. 

Lightsail URL: https://container-service-2.iugkfeabdb168.eu-central-1.cs.amazonlightsail.com/
Docker-compose URL: http://localhost:3007/

## PHP Formatter
Can be found here: https://github.com/fayepsr/ase/tree/main/src/src_php

Provides two important Endpoints:

*cHJpbnQoIjEyMyIp is the python code base64encoded*
#### Predict
curl --location --request POST 'http://localhost:8089/api/v1/highlight' \
--form 'lang="python"' \
--form 'code="cHJpbnQoIjEyMyIp"' \
--form 'secret="XXXXXXXX"' \
--form 'mode="json"'

#### Finetune
curl --location --request POST 'http://localhost:8089/api/v1/finetune' \
--form 'lang="python"' \
--form 'code="cHJpbnQoIjEyMyIp"' \
--form 'secret="XXXXXXXX"'
Our local API: http://localhost:8089/api/v1
Our public domain: https://ase-service-1.iugkfeabdb168.eu-central-1.cs.amazonlightsail.com/  

Our customers will mainly use the "predict" endpoint. Finetuning is important to improve the models accuracy.
Will be called by an Amazon Cloud Watch Event. 

## Python/Java Highlighting Learner
Can be found here: https://github.com/fayepsr/ase/tree/main/src/src_learner

Uses the given FormalModel and BaseLearner to provide highlighting and finetuning of the model. 

Important Endpoints:

*cHJpbnQoIjEyMyIp is the python code base64encoded*
#### Predict
curl --location --request POST 'http://learner:9007/predict' \
--form 'code_to_format="ZGVmIGZ1bih4LHkpOgogICAgeCArPSAxCiAgICB5IC09IHggCiAgICByZXR1cm4geQ=="' \
--form 'language="python"' \

#### Finetune
curl --location --request POST 'http://learner:9007/finetune' \
--form 'language="python"' \

Our private domain for highlighting logic: http://learner:9007